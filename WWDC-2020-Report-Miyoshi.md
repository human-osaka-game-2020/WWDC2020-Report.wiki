
# アップル社のイベント WWDC について

---

## **-目次-**
-WWDCについて-
1. [WWDCとは](#WWDC)<br>
1. [基調講演](#kichou)<br>
1. [イベント内容](#event)<br>

-5つのOSのアップデート-
1. [iOS 14](#iOS)<br>
1. [iPadOS 14](#iPadOS)<br>
1. [watchOS 7](#watchOS)<br>
1. [tvOS 14とhomekit](#tvOS)<br>
1. [macOS BigSur](#macOS)<br>

-Apple Silicon-
1. [Apple Silicon](#AppleSilicon)
1. [Apple Siliconの登場によるmac/mac bookへの変化](#AppleSiliconMAC)
1. [ArmとIntelについて](#ArmIntel)
1. [x86とx64について](#x86x64)

-その他-
1. [AirPods](#AirPods)
1. [所感と使用中のCPU](#syokan)


---

<a id="WWDC"></a>
## そもそも **WWDC** とはなんなのか

WWDC " WorldWide Developers Conference " とはアップル社が毎年開催している開発者向けのイベントである。<br>
1990年から毎年１回夏(主に６月)に開催されている。通例5日間にわたって行われ、その規模はiPhoneの躍進とともに年々拡大している。

---

<a id="kichou"></a>
## WWDCの目玉 **「基調講演」**

WWDCで特に注目を集めるのは、初日に開催される基調講演。<br>
1998年の **初代iMac** 、 2008年の **iPhone3G** のように革新的な新製品が発表される場合が多く、スティーブ・ジョブズが数々のスピーチを行ってきた場としても知られている。

---

<a id="event"></a>
# **2020年のイベント内容**

## **今年のWWDCはオンラインでの開催**

6月22日、WWDC 2020はコロナウイルスの影響によりApple社初のオンライン版での開催となった。<br>
基調講演は本社キャンパス、フィットネスセンター、製品開発施設などで事前に録画された約２時間の動画であった。<br>
主な発表内容はMacのArmベースの移行(以前はIntel)と５つのOSについてのアップデートについて、具体的なハードウェアについての発表はなし。

---

## **５つのOSのアップデート**

<a id="iOS"></a>
### **iOS 14**
* **ウィジェットをホーム画面に追加可能に**
  * ウィジェットとはGUIでウィンドウやテキストボックスが含まれるもの、天気や時間、検索ボックスなど
* **iPhone内にあるアプリを探しやすくする `"AppLibrary"`ビュー**
* **動画のピクチャーインピクチャー**
  * 検索エンジンやゲームを主として表示しながらワイプで動画を表示するもの
> ピクチャーインピクチャーの使用例<br>
![PinP](https://image.itmedia.co.jp/mobile/articles/2006/23/st52693_ios14-07.jpg)
* **Siriの起動時、通話時、FaceTimeの着信もに全画面にならずに横長窓のオーバーレイ表示に**
  * オーバーレイとは何かの表面を薄く覆うことを意味する
* **翻訳機能の追加**
  * 日本語、英語、標準中国語、仏語、独語、スペイン語、伊語、韓国語、アラビア語、ポルトガル語、露語
* **マップの自転車サポート**
> 自転車のために最適化されたルート案内<br>
![自転車マップ](https://image.itmedia.co.jp/mobile/articles/2006/23/st52693_ios14-14.jpg)
* **NFCによる車のキー機能**
  * NFCとは近距離無線通信規格のひとつで搭載されている機器同士を近づけるだけで通信ができる技術
  * 2021年製のBMW 5シリーズが対応予定

<a id="iPadOS"></a>
### **iPadOS 14**
* **iOSと同様の機能**
  * ホーム画面のウェジット
  * Siriや着信の小窓オーバーレイ表示
* **「写真」や「ミュージック」アプリでのサイドバーの追加**
* **`"Apple Pencil"`で手書きをテキストに変換**
* **検索機能の改善**

<a id="watchOS"></a>
### **watchOS 7**
* **Sleep追跡機能の追加**
* **手洗いを検知し適切な清浄時間を知らせる手洗いサポート**
* **サイクリングとダンスをサポートするフィットネス(旧名称 アクティビティ)**

<a id="tvOS"></a>
### **tvOS 14とHomeKit**
* **AirPodsとのオーディオ共有の改善**
* **HomeKitのホームカメラの顔認識**
* **スマートライトの色温度オプションサポート**

<a id="macOS"></a>
### **macOS BigSur**
* **デザインをiOS/iPadOSと統一**
  * `"Dock"`のアイコンは最近のiOSなどのデザインに近づけられた
  * 右上のコントロールセンターもiOSなどのデザインと近いものになった
  > Big Surのデスクトップ<br>
  ![MacUI](https://image.itmedia.co.jp/pcuser/articles/2006/23/si7101-BS-02.jpg)
* **独自ブラウザ「Safari」のアップデート**
  * 頻繁に訪れるサイトの表示速度がGoogle Chromeと比べて平均50％の高速化
  * タブにカーソルを合わせたときページのプレビューが可能に
  * 拡張機能がApp Store経由でダウンロード可能に
* **「メッセージ」アプリの新機能**
  * 検索機能の向上により添付ファイルの検索がしやすくなる
  * お気に入りの会話を一番上にピン止めする機能
* **「マップ」アプリの新機能**
  * スポットの案内表示機能
  * 目的地の360度ビューを確認できる`"Look Around"`機能
  * Mac上で作ったルート情報をiPhoneに直接送信する機能
* **Big Surが稼働するMacは以下の通り**
  ```
  MacBook     :2015年以降のモデル
  MacBook Air :2013年以降のモデル
  MacBook Pro :2013年以降のモデル
  Mac mini    :2014年以降のモデル
  iMac        :2014年以降のモデル
  iMac Pro    :全てのモデル
  Mac Pro     :2013年以降のモデル
  ```

---

<a id="AppleSilicon"></a>
## **Apple Siliconへの移行**

Apple SiliconはApple社が独自に開発するプロセッサで開発は10年以上にもなる。<br>
WWDC2020では新OS`"macOS Big Sur"`でデモンストレーションを実施した。<br>
Apple Silicon搭載モデルは2020年末から出荷を開始し今後２年かけて移行を促進する。<br>
>**Apple Siliconで動作する新OS `"macOS Big Sur"`**<br>
![AppleSiliconで動作するmacOSBigSur](https://image.itmedia.co.jp/pcuser/articles/2006/23/ht0623_ta02.jpg)

>**AdobeやMicrosoftとも共同開発を進めており両社のアプリが滑らかに動作する様子をデモンストレーションで公開した**<br>
![アプリが滑らかに動作する様子](https://image.itmedia.co.jp/pcuser/articles/2006/23/ht0623_ta07.jpg)

Apple Siliconの開発はiPadを含めワットあたりの性能向上を目標にしてきた。<br>
10年以上の開発の結果、iPhoneの性能は初代に比べて100倍、iPadのグラフィックス性能は1000倍になった。

<a id="AppleSiliconMAC"></a>

### **Apple Siliconの登場によるmac/mac bookへの変化**

**パフォーマンスと省電力の両立**<br>
現在のMacBook AirやMacBook Proは6時間ほど電池が持つが、Apple Siliconに移行することでパフォーマンスを落とすことなく、さらに電力の消費を抑えることができる。<br>

**Apple Siliconは快適に動作するのか**<br>
WWDC2020で動作させたmac miniにはA12Z BionicというArmCPUが使われており、性能は最近発売されたばかりのMacBook Proに搭載されたモバイル用Intel i5 第10世代とほぼ同等のスコアを出している。<br>
<img src="https://www.sin-space.com/wp-content/uploads/2020/06/XT4F92391-1024x683.jpg" width="500"> <br>
他にもMicrosoft OfficeのWord,Excel,PowerPoint、AdobeのPhotoShop、Final Cut Pro Xが快適に動作する様子が公開された。

**IntelをエミュレートするRosetta 2**<br>
Apple Siliconに対応していないIntelベースのアプリはRosetta 2によってエミュレートされるので問題なく動作する。<br>
基本講演では3Dゲームや3DモデルをRosetta 2で動作させたが快適に扱っていた。

**iPhone, iPadのアプリが使える**<br>
Apple SiliconはiPhone, iPadのプロセッサをベースとしているためiOSアプリをMacで起動で## きる


**Apple Silicon採用のMacシリーズでもThunderboltは利用可能** <br>
AppleとIntelが共同開発したデータ転送技術の`Thunderbolt`はApple Siliconに移行することで廃止の可能性も示唆されていた。


<a id="ArmIntel"></a>
## **ArmとIntelとはなにか**

**Intelとは**

Intel社はアメリカの半導体メーカーで主にCPUを作っている。<br>
Intel製のCPUの販売台数シェア率は2019年3月時点で業界トップである。<br>
しかし、ライバル社のAMDが新技術を載せたRyzen3を発売したことからIntelのシェア率は徐々に下がっている。<br>
<img src="https://d1nzh4uot4722i.cloudfront.net/files/rcms_conv_webp/files/user/201904011920_1_1554114027.webp?v=1576475867" width="500"><br>
Intel製のCPUは同社で開発しているIntel製の命令セットを採用している。<br>

**Armとは**

<img src="http://p.e-words.jp/img/ARM_Logo.png" width="300"><br>
ArmとはイギリスのArmホールディングスの作るCPUを動作させるための命令セットでありCPU自体の製造・販売はしていない。<br>
Armの特徴は命令の数の少なさ、消費電力の低さ、比較的シンプルな構造である。<br>
メーカーが異なっても命令セットを共有しているため、ソフトウェアの互換性を確保することも比較的容易に行える。<br>
そのため産業機器や家電製品の一部として組み込まれるコンピューターシステムの心臓部として人気が高い。<br>
CPU市場のうちパソコン向けだとIntel社のCPUと各社の互換製品が主流だが、スマートフォンやタブレット端末向けだと市場の大半をArm系製品が占めている。<br>
また、Intel系製品が強かったサーバー市場でもサーバー向けに特化したArm系CPUが開発され、電力効率を重視するデータセンター事業者などに高く評価されている。<br>

---

<a id="x86x64"></a>

## **x86 x64とはなにか**

**x86 x64はパソコンのビット数を表している**

<img src="https://news.mynavi.jp/article/20200416-1018112/images/001.jpg" width="500"><br>
パソコンのビット数とはCPUが扱うことのできる情報量を示し、x86は32ビット、x64は64ビットを指す。<br>
1ビットなら0と1の2つ、2ビットなら00,01,10,11の4つというように1ビット増えると情報量は2倍になる。<br>
そのため64ビットは32ビットを単純に2倍したものではなく、それぞれの情報量は2の32乗(約43億)と2の64乗(約1845京)となる。<br>

**x86の誕生**

32ビットがx32ではなくx86と呼ばれているのはIntelのマイクロプロセッサ(MPU)の型番が由来となっている。<br>
1978年にIntelが開発したMPUの型番が`8086`であり、1989年に発売さえた`80486`まで`〇〇86`という型番が使用されていた。<br>
これらの製品に使われている命令セットの名称がx86であり、製品シリーズの名称でもある。<br>

**x64の誕生**

x86命令セットは16ビットから始まり、32ビット拡張版を経て64ビットに拡張された。<br>
64ビット版x86は、x86の互換製品を製造していたAMDが2000年に`x86-x64`の名前で発表され、2003年に`AMD64`の名前で実装された。<br>
続いてIntelが実装した命令セットに`Intel64`があり、これらAMD64互換の命令セットを総じてx64と呼ぶ。<br>

---

<a id="AirPods"></a>
### AirPodsの新機能
* Bluetooth接続するデバイスの自動切り替え機能
  * 例を挙げるとiPhoneで音楽を聴いている時にMacBookで動画を再生すると接続先が自動でMacBookに切り替わる
* Spatial Audio機能
  * AirPods Proのみで提供される3Dサラウンドのようなもの
>SpatialAudioのイメージ<br>
![SpatialAudioのイメージ](https://image.itmedia.co.jp/news/articles/2006/23/koya_spatial.png)

---

<a id="syokan"></a>
## **所感**

iOS、iPadOSはAndroidの便利な機能を中心に日常生活を便利にする機能が足されていて、現在Androidを使っているがiPhoneに乗り換えるのもアリだなと思った。<br>
macOSが年々進化してWindowsを超える日もそう遠くないのではないか。<br>
現在Apple製品は一切使ってないがデバイスを購入する際の選択肢には入るのでこういった情報は今後も仕入れていきたい。
と思ったが、iPhoneは物理的な問題(ライトニング端子、ミュートスイッチ、指紋認証など)で自分には適しておらず、macにおいては拡張性が皆無であり、そもそもゲーム用途ではない(IntelCPUからArmCPUになるので尚更)と思うのでAndroidとWindowsをメインに使っていくことにする。

**自分のPC、スマホに載っているCPU**

現在使用しているPCは2つ(デスクトップとラップトップ)では両方ともIntel製のCPUが載っている。<br>
パソコンのCPUを確認する方法はいくつかあるが`設定 → システム → バージョン情報`を確認するのが一番早いと思われる。<br>
<img src="https://pc-etcetera.com/wp-content/uploads/2018/05/f73df8b1b53d6e35bfb9585a2ae9a22c.png" width="500">

デスクトップには`Intel Corei7-9700KF`　ラップトップには`Intel Corei7-9750H`が搭載されていた。<br>

スマートフォンはAndroidでSHARPの`AQUOS Sense2(SH-M08)`を使用している。
CPUは[ホームページ](https://jp.sharp/products/shm08/spec.html)を確認したところQualcommの`Snapdragon 450`が搭載されていた。<br>

---

[参考サイト](https://www.itmedia.co.jp/news/articles/2006/23/news063.html)<br>
[ARM参考](http://e-words.jp/w/ARM.html)<br>
[Intel参考](https://www.bcnretail.com/market/detail/20190401_112332.html)<br>
[x86,x64参考](https://news.mynavi.jp/article/20200416-1018112/#ID1)<br>

著・三好