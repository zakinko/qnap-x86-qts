# qnap-x86-qts

QNAP の QTS を Alpine Linux の土台で動かす firmware のうち、32 bit の Intel Atom の機種の分。
系統の名前は Alpine の architecture の名前に合わせている。

どの系統にも使う物 (gcompat と musl へのパッチ、Alpine のプログラムを入れる
スクリプト、試験) は qts-alpine に置く。ここに置くのは、この系統だけの物
(機種ごとの設定、カーネル、起動の手順、試験の結果) に限る。

QNAP の file、できたイメージ、鍵は入れない。

## 対象

- TS-439 Pro (QTS 4.2.6)。いまは qts-alpine の old/439 に在る
