# BSDカーネルの設計と実装 読書会

無事に完走しました！

* [会場情報](https://bitbucket.org/7shi/ikebin/wiki/sched)
* 本の対象はFreeBSD 5.2-R (P.15より)
    * オンラインでソースを参照 ⇒ http://fxr.watson.org/

## 進捗状況

章 | ページ | タイトル | 進捗 | 年月
---:|-------|---------|----:|---
1|P.39～57|歴史と目標|100%|2012.[7(1)](http://atnd.org/events/30174)
2|P.59～86|FreeBSDの設計概要|100%|2012.[7(1)](http://atnd.org/events/30174),[7(2)](http://atnd.org/events/30671)
3|P.87～113|カーネルサービス|100%|2012.[8](http://atnd.org/events/31042),[11](http://www.zusaar.com/event/422055)
4|P.117～172|プロセス管理|100%|2012.[9](http://atnd.org/events/31872),[10](http://www.zusaar.com/event/391154),[11](http://www.zusaar.com/event/422055)
5|P.173～252|メモリ管理|100%|2012.[12(1)](http://www.zusaar.com/event/451004),[12(2)](http://www.zusaar.com/event/466003),2013.[1](http://www.zusaar.com/event/478005),[2](http://www.zusaar.com/event/488004),[3](http://www.zusaar.com/event/523053),[4](http://www.zusaar.com/event/604003),[5](http://connpass.com/event/2339/),[6](http://connpass.com/event/2534/),[7](http://connpass.com/event/2690/)
6|P.255～301|入出力システムの概要|100%|2013.[7](http://connpass.com/event/2690/),[8](http://connpass.com/event/3029/),[9](http://connpass.com/event/3364/)
7|P.303～333|デバイス|100%|2013.[10](http://connpass.com/event/3579/),[11](http://connpass.com/event/3897/)
8|P.335～424|ローカルファイルシステム|100%|2013.[11](http://connpass.com/event/3897/),2014.[1](http://connpass.com/event/4472/),[2](http://connpass.com/event/4809/),[3](http://connpass.com/event/5248/),[4](http://connpass.com/event/5579/),[5](http://connpass.com/event/6165/),[6](http://connpass.com/event/6582/),[7](http://connpass.com/event/7088/),[8](http://connpass.com/event/7793/)
9|P.425～454|ネットワークファイルシステム|100%|2014.[9](http://connpass.com/event/8153/),[10](http://connpass.com/event/9295/)
10|P.455～472|端末デバイス管理|100%|2014.[7](http://connpass.com/event/7088/),[8](http://connpass.com/event/7793/)
11|P.475～509|プロセス間通信|100%|2014.[10](http://connpass.com/event/9295/),[11](http://connpass.com/event/9493/)
12|P.511～550|ネットワーク通信|100%|2014.[12](http://connpass.com/event/10280/),2015.[1](http://connpass.com/event/10945/)
13|P.551～627|ネットワークプロトコル|100%|2015.[1](http://connpass.com/event/10945/),[2](http://connpass.com/event/11499/),[3](http://connpass.com/event/12110/),[4](http://connpass.com/event/13047/),[5](http://connpass.com/event/13825/)
14|P.631～653|起動と終了|100%|2015.[5](http://connpass.com/event/13825/),[6](http://connpass.com/event/15673/)

## 開催履歴

2015.06.28(日) [BSDカーネルの設計と実装 読書会 (35) 最終回](http://connpass.com/event/15673/)
* P.639（14.4.2 カーネルスレッドの初期化）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート: [BSDカーネルの設計と実装 読書会 (35) 最終回 まとめ #readDaemon](http://www.shigemk2.com/entry/readdaemon35_final)

2015.05.23(土) [BSDカーネルの設計と実装 読書会 (34)](http://connpass.com/event/13825/)
* P.613（13.10.3 鍵管理）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート: [BSDカーネルの設計と実装 読書会 (34) まとめ #readDaemon](http://www.shigemk2.com/entry/readdaemon34)

2015.04.05(日) [BSDカーネルの設計と実装 読書会 (33)](http://connpass.com/event/13047/)
* P.588（13.7.5 再送処理）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート: [BSDカーネルの設計と実装 読書会 (33) #readDaemon](http://shigemk2.hatenablog.com/entry/readdaemon33)

2015.03.14(土) [BSDカーネルの設計と実装 読書会 (32)](http://connpass.com/event/12110/)
* P.568（13.4.1 TCP接続の状態）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート: [BSDカーネルの設計と実装 読書会 (32) #readDaemon](http://shigemk2.hatenablog.com/entry/readdaemon32)

2015.02.15(日) [BSDカーネルの設計と実装 読書会 (31)](http://connpass.com/event/11499/)
* P.553（13.1.1 IPv4アドレス）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート: [BSDカーネルの設計と実装 読書会 (31) #readDaemon](http://shigemk2.hatenablog.com/entry/2015/02/15/BSD%E3%82%AB%E3%83%BC%E3%83%8D%E3%83%AB%E3%81%AE%E8%A8%AD%E8%A8%88%E3%81%A8%E5%AE%9F%E8%A3%85_%E8%AA%AD%E6%9B%B8%E4%BC%9A_%2831%29_%23readDaemon)

2015.01.25(日) [BSDカーネルの設計と実装 読書会 (30)](http://connpass.com/event/10945/)
* P.537（12.5.2 経路選択）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート: [BSDカーネルの設計と実装 読書会 (30) #readDaemon](http://shigemk2.hatenablog.com/entry/2015/01/25/BSD%E3%82%AB%E3%83%BC%E3%83%8D%E3%83%AB%E3%81%AE%E8%A8%AD%E8%A8%88%E3%81%A8%E5%AE%9F%E8%A3%85_%E8%AA%AD%E6%9B%B8%E4%BC%9A_%2830%29_%23readDaemon)

2014.12.27(土) [BSDカーネルの設計と実装 読書会 (29)](http://connpass.com/event/10280/)
* P.514（12.1.2 通信プロトコル）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート: [BSDカーネルの設計と実装 読書会 (29) #readDaemon](http://shigemk2.hatenablog.com/entry/2014/12/27/BSD%E3%82%AB%E3%83%BC%E3%83%8D%E3%83%AB%E3%81%AE%E8%A8%AD%E8%A8%88%E3%81%A8%E5%AE%9F%E8%A3%85_%E8%AA%AD%E6%9B%B8%E4%BC%9A_%2829%29_%23readDaemon)

2014.11.24(月) [BSDカーネルの設計と実装 読書会 (28)](http://connpass.com/event/9493/)
* P.488（11.4 データ構造）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート: [BSDカーネルの設計と実装 読書会 (28) #readDaemon](http://shigemk2.hatenablog.com/entry/2014/11/24/BSD%E3%82%AB%E3%83%BC%E3%83%8D%E3%83%AB%E3%81%AE%E8%A8%AD%E8%A8%88%E3%81%A8%E5%AE%9F%E8%A3%85_%E8%AA%AD%E6%9B%B8%E4%BC%9A_%2828%29_%23readDaemon)

2014.10.19(日) [BSDカーネルの設計と実装 読書会 (27・再)](http://connpass.com/event/9295/)  
~~2014.10.13(月) 【延期】[BSDカーネルの設計と実装 読書会 (27)](http://connpass.com/event/8857/)~~
* P.442（9.3 性能向上のための技術）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート
    * [FreeBSD NFSおさらい](http://shigemk2.hatenablog.com/entry/2014/10/19/FreeBSD_NFS%E3%81%8A%E3%81%95%E3%82%89%E3%81%84)
    * [9.3 性能向上のための技術](http://shigemk2.hatenablog.com/entry/2014/10/19/9.3_%E6%80%A7%E8%83%BD%E5%90%91%E4%B8%8A%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E6%8A%80%E8%A1%93)
    * [9.3.1 リース](http://shigemk2.hatenablog.com/entry/2014/10/19/9.3.1_%E3%83%AA%E3%83%BC%E3%82%B9)
    * [11 プロセス間通信](http://shigemk2.hatenablog.com/entry/2014/10/19/11_%E3%83%97%E3%83%AD%E3%82%BB%E3%82%B9%E9%96%93%E9%80%9A%E4%BF%A1)
    * [11.1.1 ソケットの利用](http://shigemk2.hatenablog.com/entry/2014/10/19/11.1.1_%E3%82%BD%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E5%88%A9%E7%94%A8)
    * [11.2 実装の構造と概要](http://shigemk2.hatenablog.com/entry/2014/10/19/11.2_%E5%AE%9F%E8%A3%85%E3%81%AE%E6%A7%8B%E9%80%A0%E3%81%A8%E6%A6%82%E8%A6%81)

2014.09.20(土) [BSDカーネルの設計と実装 読書会 (26)](http://connpass.com/event/8153/)
* P.425（第9章 ネットワークファイルシステム）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート
    * [ネットワークファイルシステム1 歴史と概要](http://shigemk2.hatenablog.com/entry/2014/09/20/%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A01_%E6%AD%B4%E5%8F%B2%E3%81%A8%E6%A6%82%E8%A6%81_%23readDaemon)
    * [ネットワークファイルシステム2 NFSの構造と動作の仕組み](http://shigemk2.hatenablog.com/entry/2014/09/20/%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A02_NFS%E3%81%AE%E6%A7%8B%E9%80%A0%E3%81%A8%E5%8B%95%E4%BD%9C%E3%81%AE)

2014.08.17(日) [BSDカーネルの設計と実装 読書会 (25)](http://connpass.com/event/7793/)
* P.416（8.9.7 ブロックのクラスタ化）～
* P.461（10.5 プロセスグループ、セッション、端末制御）～

2014.07.26(土) [BSDカーネルの設計と実装 読書会 (24)](http://connpass.com/event/7088/)
* P.455（10 端末デバイス管理）～P.461（10.4 tty構造体）
* P.412（8.9.6 割り当てメカニズム）～
* [@shigemk2](https://twitter.com/shigemk2)さんによるレポート
    * [割り当てメカニズム](http://shigemk2.hatenablog.com/entry/2014/07/26/%E5%89%B2%E3%82%8A%E5%BD%93%E3%81%A6%E3%83%A1%E3%82%AB%E3%83%8B%E3%82%BA%E3%83%A0)

2014.06.21(土) [BSDカーネルの設計と実装 読書会 (23)](http://connpass.com/event/6582/)
* P.398（8.8 ローカルファイル保管機構）～

2014.05.24(土) [BSDカーネルの設計と実装 読書会 (22)](http://connpass.com/event/6165/)
* P.380（8.6.9 新規ディレクトリの依存管理）～

2014.04.27(日) [BSDカーネルの設計と実装 読書会 (21)](http://connpass.com/event/5579/)
* P.372（8.6.3 ビットマップの依存管理）～

2014.03.09(日) [BSDカーネルの設計と実装 読書会 (20)](http://connpass.com/event/5248/)
* P.395（8.7.4 スナップショットの性能評価）～
* P.365（8.6 ソフトアップデート）～

2014.02.16(日) [BSDカーネルの設計と実装 読書会 (19)](http://connpass.com/event/4809/)
* 【後回し】P.365（8.6 ソフトアップデート）～
* P.389（8.7 ファイルシステムのスナップショット）～

2014.01.25(土) [BSDカーネルの設計と実装 読書会 (18)](http://connpass.com/event/4472/)
* P.345（8.2.5 動的inode）～

2013.11.30(土) [BSDカーネルの設計と実装 読書会 (17)](http://connpass.com/event/3897/)
* P.326（7.5.2 自動コンフィグレーションにかかわるデータ構造）～

2013.10.14(月) [BSDカーネルの設計と実装 読書会 (16)](http://connpass.com/event/3579/)
* P.303（第7章 デバイス）～

2013.09.22(日) [BSDカーネルの設計と実装 読書会 (15)](http://connpass.com/event/3364/)
* P.284（第6章 入出力システムの概要 6.5.3 パス名の解釈）～

2013.08.31(土) [BSDカーネルの設計と実装 読書会 (14)](http://connpass.com/event/3029/)
* P.261（第6章 入出力システムの概要 6.2.2 キャラクタ指向型デバイス）～

2013.07.20(土) [BSDカーネルの設計と実装 読書会 (13)](http://connpass.com/event/2690/)

章         |ページ
-------------|---
5.11.2       |226
6.1～6.2.1   |255

2013.06.09(日) [BSDカーネルの設計と実装 読書会 (12)](http://connpass.com/event/2534/)

章         |ページ
-------------|---
5.4          |189
5.10.4       |217

2013.05.19(日) [BSDカーネルの設計と実装 読書会 (11)](http://connpass.com/event/2339/) | [togetter](http://togetter.com/li/506601)

章         |ページ|担当      |リンク
-------------|---|----------|------
5.13.4       |247|kagamiwari |http://www.slideshare.net/kagamiwari/2013-0609bsd-22675351
5.13.5～5.13.7|248|geek_alice |http://www.slideshare.net/geek_alice/bs-dread5135
演習問題について|- |K5_sem     |

2013.04.27(土) [BSDカーネルの設計と実装 読書会 (10)](http://www.zusaar.com/event/604003)

章         |ページ|担当      |リンク
-------------|---|----------|------
5.13         |237|miettal    |http://www.slideshare.net/miettal/bsd-10513-237p239p
5.13.2       |242|geek_alice |http://www.slideshare.net/geek_alice/bsd-daemon-read-17555392
5.13.3       |245|alumican   |

2013.03.23(土) [BSDカーネルの設計と実装 読書会 (9)](http://www.zusaar.com/event/523053)

章  |ページ|担当    |リンク
------|---|----------|------
5.12.3|235|K5_sem     |
5.12.4|236|takarakasai|
5.13.1|240|7shi       |なし

2013.02.09(土) [BSDカーネルの設計と実装 読書会 (8)](http://www.zusaar.com/event/488004)

章 |ページ|担当    |リンク
------|---|---------|------
5.12.1|230|alumican  |
5.12.2|231|geek_alice|なし

2013.01.06(日) [BSDカーネルの設計と実装 読書会 (7)](http://www.zusaar.com/event/478005)

章    |ページ  |担当      |リンク
------|--------|-----------|------
5.11.1|224～226|miettal     |http://www.slideshare.net/miettal/bsd-75111-224226p
5.12  |228～230|syuu1228    |

2012.12.22(土) [BSDカーネルの設計と実装 読書会 (6)](http://www.zusaar.com/event/466003)
* P.173～（第5章メモリ管理）

章            |ページ  |担当   |リンク
--------------|--------|--------|------
5.10          |212～214|shinaisan|
5.10.1        |214～215|K5_sem   |
5.10.2～5.10.3|215～216|miettal  |http://www.slideshare.net/miettal/bsd-5-5102-215216p
5.11          |220～224|syuu1228 |

2012.12.08(土) [BSDカーネルの設計と実装 読書会 (5)](http://www.zusaar.com/event/451004)
* P.173～（第5章メモリ管理）

章      |ページ  |担当      |リンク
--------|--------|---------|------
5.1     |173～179|miettal  |http://www.slideshare.net/miettal/bsd-551-173179p
5.2     |179～181|K5_sem   |
5.3     |182～188|7shi     |http://sdrv.ms/160BJhK
5.5     |194～203|alumican |http://www.slideshare.net/yutakamatsuzawa/bsd-15871824
5.6     |203～207|shinaisan|http://www.slideshare.net/shinaisan/read-daemon-on-20121208-by-shinaisan
5.7～5.9|207～212|[[furandon_pig]]|[[furandon_pig 20121222]]

2012.11.10(土) [BSDカーネルの設計と実装 読書会 (4)](http://www.zusaar.com/event/422055)
* P.170～171（第4章プロセス管理 演習問題）
* P.100～112（第3章カーネルサービス 3.5～演習問題）

章      |ページ  |リンク
--------|--------|------
3.5     |100～103|http://www.slideshare.net/miettal/35-15114216
3.6     |103～104|http://sdrv.ms/PLO6qD
3.7     |105～108|
3.8～3.9|108～112|

2012.10.08(月) [BSDカーネルの設計と実装 読書会 (3)](http://www.zusaar.com/event/391154)
* P.147～171（第4章 プロセス管理 4.5～練習問題）

章          |ページ  |リンク
------------|--------|------
4.5～4.6    |147～149|
4.7         |149～152|http://www.slideshare.net/miettal/bsd-3-47-149152p
4.7.1～4.7.3|152～156|
4.8～4.8.2  |156～161|
4.9         |161～163|
4.9.1～4.9.3|164～167|http://sdrv.ms/Q7VcSW
4.10        |168～169|

2012.09.16(日) [BSDカーネルの設計と実装 読書会 (2)](http://atnd.org/events/31872)
* P.117～146（第4章 プロセス管理 4.1～4.4.6）
* [板書](02)

2012.08.25(土) [BSDカーネルの設計と実装 読書会 (1)](http://atnd.org/events/31042)
* P.87～99（第3章 カーネルサービス 3.1～3.4.2）

2012.07.22(日) [UNIX 4.3BSDの設計と実装 読書会 (2)](http://atnd.org/events/30671)
* P.22～43（第2章 4.3BSD 設計概要 2.2～練習問題）

2012.07.08(日) [UNIX 4.3BSDの設計と実装 読書会 (1)](http://atnd.org/events/30174)
* P.i～21（献辞～原著の序～訳者の序～第1章～第2章 2.1）
