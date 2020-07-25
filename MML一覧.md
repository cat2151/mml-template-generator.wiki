# PCで演奏できるMML一覧

主にPCで鳴らせるMMLについて一覧化し、MMLを新たにさわる人のハードルをできるだけ小さくする。

| ドライバ名など  | 拡張子※1 | Windows※2 | 対応※3| 備考 |
|:-----------|:------------|:------------|:-------------|:-------------|
| SiON | - | 演奏可 | 対応※4 | FLASH※5 |
| MCK   | NSF | 演奏可 |    対応 | ppmck exを含む   |
| OFGS2     |NSF | 演奏可 | 対応 |     |
| NSD.Lib       |NSF | 演奏可 | 対応 |  |
| MGSC       |MGS | 演奏可 | 対応 |  |
| MXDRV | MDX | 演奏可 | 対応 ||
| NRTDRV | NRD | 演奏可※6 | 対応 ||
| GBMC | GBS | 演奏可※7 | 対応 ||
| HuSIC | HES | 演奏可※7 | 対応 ||
| PicoMML | - | 不可 | 対応 ||
| テキスト音楽「サクラ」 | MID | 演奏可 | 対応 ||

* ※1 : MMLコンパイル後の音楽データファイルの拡張子
* ※2 : "演奏可"のものは、Windows単体でMMLコンパイルから演奏まで完結できる。×は別途ハードウェアが必要
* ※3 : [MMLtemplateGenerator](http://cat2151.github.io/MML-template-generator/)の対応状況
* ※4 : MMLtemplateGeneratorの中間MMLはSiONフォーマットなのでSiONで鳴らせる
* ※5 : [FLASH未対応ブラウザではPico.js + Sionic.jsで鳴らせる](http://cat2151.github.io/MML-editor/#?p=uDritZeglkEVuAtkrisSriiuF)
* ※6 : 公式インストール手順どおりにインストールするだけでWindows上でコンパイルから演奏まで可能
* ※7 : インストールはアーカイブ展開すれば完了。bat実行のみでMMLコンパイル可能。適宜プレイヤで演奏可能

# MMLごとの情報ページ一覧

| ドライバ名など  | 情報ページ※1 | リンク最終チェック日 |
|:-----------|:------------|:------------|
| SiON | https://github.com/keim/SiON | 2016/03/18 |
| MCK   | http://wikiwiki.jp/mck/ |2016/03/18 |
| OFGS2     |   http://offgao.net/ofgs/  |2016/03/18 |
| NSD.Lib       | http://shaw.la.coocan.jp/nsdl/ |2016/03/18 |
| MGSC | https://msxplay.com/editor.html | 2020/07/25 |
| MXDRV | http://gorry.haun.org/mx/ |2016/03/18 |
| NRTDRV | http://nrtdrv.sakura.ne.jp/ | 2016/03/18 |
| GBMC | [http://www.geocities.jp/submarine600/html/...](http://www.geocities.jp/submarine600/html/sounddriver.html) | 2016/03/30 |
| HuSIC | http://prgterrace.wiki.fc2.com/wiki/HuSIC | 2016/03/30 |
| PicoMML | [https://itunes.apple.com/jp/app/...](https://itunes.apple.com/jp/app/id442345463?mt=8&ign-mpt=uo%3D4) | 2016/03/30 |
| テキスト音楽「サクラ」 | http://oto.chu.jp/top/ | 2016/03/30 |

* ※1 : 公式が見つからないものは適宜代替ページを記載
