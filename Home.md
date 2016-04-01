# awkでMacBookの電池情報を表示するシェルスクリプト
## はじめに
MacBookを持ち歩いているとバッテリーの持ちが気になります。
あと何分ぐらい持つのかな？というのとは別に、電池寿命まであとどのくらいだろう？というのが気になります。  

System Informationで充電回数を見ることができるんですが、いちいちアップルメニューからウィンドウを開いて確認するのも煩わしい。
どうにかならないかと調べてみたら、ioregというコマンドでSystem Information情報を取れることがわかりました。
これを使って必要な情報を加工してみました。

## ioregの処理をワンライナーでやる
<script src="https://gist.github.com/Takeru-chan/7f1b2c6732fc753c32f4.js"></script>
パイプで繋いでみたら一行でできました。
３つのコマンドを使いました。
[さすがに長いのでスクリプトファイル化したのがこのシェルスクリプトです。](https://github.com/Takeru-chan/blife)  

- ioreg：Macのシステム情報を表示するコマンドです。-lで全ての情報を表示します。  
- grep：awkが処理するデータ量を減らすために"product-name"、"CycleCount"または"Capacity"を含むデータを抽出します。  
- awk：処理の肝です。grepで前処理したデータから必要なものだけ切り出して計算結果を表示しています。  

実行結果は下記のようになります。
残充放電回数とSOHの値が電池寿命の目安です。
すでに80%まで落ちていてちょっとショック。。。  

```
Takeru-MBP:~ takeru$ blife
Your MacBook's Battery status is
Charge Remaining        2601(mAh)
State of Charge         46%
Cycle Count             81
Cycle Count Remaining   919
Full Charge Capacity    5549(mAh)
State of Health         80.4%
```

## grepで下ごしらえする
ioregを実行してみたらものすごい量のデータが流れて行きました。
試しにwcで行数を数えてみたら8710行。(^_^;  
awkは処理が遅いうえioregデータの一部にやたら長い行があってそもそも処理しきれないのでgrep出前処理をします。
8710行あったデータが7行に減りました。このうち必要なのは6です。  

```
Takeru-MBP:~ takeru$ ioreg -l | wc
    8710   69414 1199662
Takeru-MBP:~ takeru$ ioreg -l | grep '\(product-name\)\|\(CycleCount\)\|\(Capacity\)'
    |   "product-name" = <"MacBookPro8,2">
    | |           "MaxCapacity" = 5549
    | |           "CurrentCapacity" = 2404
    | |           "LegacyBatteryInfo" = {"Amperage"=18446744073709550622,"Flags"=4,"Capacity"=5549,"Current"=2404,"Voltage"=11180,"Cycle Count"=81}
    | |           "CycleCount" = 81
    | |           "DesignCapacity" = 6900
    | |           "DesignCycleCount9C" = 1000
```

リチウムイオンバッテリーは充放電回数が寿命の指標になります。
劣化の度合いは満充電容量値の低下(SOH:State Of Health)で測ります。
従ってシステム情報からは充放電回数と充電容量を取り出せば良いことになります。  

- MaxCapacity：現時点での最大充電容量（mAh）。  
- CurrentCapacity：現在の充電容量（mAh）。  
- CycleCount：現在までの充放電回数。  
- DesignCapacity：初期充電容量（mAh）。新品の時の最大充電可能容量です。  
- DesignCycleCount9C：規定充放電回数。これを超えると電池寿命です。  

これらの数値を読み取ることができれば、あとは計算して結果を表示するだけ。
ちなみにSOHの計算は(MaxCapacity/DesignCapacity)*100です。  

## awkで処理する
awkは行単位でいろんなデータ処理ができるフィルタプログラムです。
デフォルトはスペースで区切られたデータをそれぞれ処理してゆきます。
なのでgrepで切り出されたioregの出力は扱いやすそうなフォーマットですね。  

各行のデータを見ると、最後のデータが必要な数値になっています。
そしてその２つ前にある""で囲まれたデータ（スペースで区切られたものがデータなので=もひとつのデータです）がデータの種類を表しています。
処理としては各行の後ろから３つ目のデータを見て取捨選択をし、必要なものだけ最後のデータを取り込めばよさそうです。  

わかりやすいように今回のスクリプトからawkの部分だけ取り出してみました。
行の途中でも行末に\を置くことでエラーを回避できます。  

```
awk '{
    if($(NF-2)=="\"product-name\"")model=$NF;
    else if($(NF-2)=="\"MaxCapacity\"")curCap=$NF;
    else if($(NF-2)=="\"CurrentCapacity\"")Cap=$NF;
    else if($(NF-2)=="\"CycleCount\"")curCC=$NF;
    else if($(NF-2)=="\"DesignCapacity\"")maxCap=$NF;
    else if($(NF-2)~"\"DesignCycleCount")maxCC=$NF}
END{
    if(model!~"MacBook")print "Effective only on the MacBook.\n";
    else{
        if(curCap!=0)SOC=100*Cap/curCap;                    # 除算エラー避け
        if(maxCap!=0)SOH=100*curCap/maxCap;                 # 除算エラー避け
        printf("Your MacBook\047s Battery status is\n"      \
            "Charge Remaining\t%d\(mAh\)\n"                 \
            "State of Charge\t\t%d%%\n"                     \
            "Cycle Count\t\t%d\n"                           \
            "Cycle Count Remaining\t%d\n"                   \
            "Full Charge Capacity\t%d\(\mAh\)\n"            \
            "State of Health\t\t%3.1f%%\n\n",
            Cap,SOC,curCC,maxCC-curCC,curCap,SOH)}
    }'                                                      |
```

awkは{}で囲まれた処理を各行のデータに対して実行します。
ただし{}の前にBEGINまたはENDがある処理は、それぞれデータ処理の前か後に一回だけ実行されます。  

今回のスクリプトは2行目から7行目で入力されたデータの処理をおこないます。
$NFが最後のデータ、$(NF-2)が最後のデータの二つ前を表しており、ifかelse ifかの違いはあるもののいずれの行も$(NF-2)の値をチェックして$NFの値を取り込んでいます。  

9行めではMacBookシリーズであるかどうかをチェックしています。
電池を持たないMacの場合に正しいデータを取得できないおそれがあるためMacBookシリーズ以外では以降の処理をスキップすることでエラーを回避します。
また、万が一割り算の分母が0になるデータが取れてしまった場合にエラーで止まるのを回避するため、11,12行目で除算エラーチェックをしています。  

全ての情報を処理して必要なデータを取り込んだら、最後にprintfで結果を表示します。
printfは""で囲まれた文字列を表示しますが、文字列中にある%で始まるフォーマット指定に従い、後に続く変数の内容を表示します。  
