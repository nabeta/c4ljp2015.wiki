このページは、[Code4Lib JAPAN Conference 2015](http://wiki.code4lib.jp/wiki/C4ljp2015)での発表「[電子ジャーナルリスト徹底活用法 - 楽しい電子ジャーナル管理のために](http://wiki.code4lib.jp/wiki/C4ljp2015/presentation#.E9.9B.BB.E5.AD.90.E3.82.B8.E3.83.A3.E3.83.BC.E3.83.8A.E3.83.AB.E3.83.AA.E3.82.B9.E3.83.88.E5.BE.B9.E5.BA.95.E6.B4.BB.E7.94.A8.E6.B3.95_-_.E6.A5.BD.E3.81.97.E3.81.84.E9.9B.BB.E5.AD.90.E3.82.B8.E3.83.A3.E3.83.BC.E3.83.8A.E3.83.AB.E7.AE.A1.E7.90.86.E3.81.AE.E3.81.9F.E3.82.81.E3.81.AB.EF.BC.88.E7.94.B0.E8.BE.BA_.E6.B5.A9.E4.BB.8B.EF.BC.89)」の説明資料のページです。

# 使用するジャーナルリストの一覧

## 誰でも入手できるもの

* [Scopusのタイトルリスト](http://www.elsevier.com/solutions/scopus/content)
  * [XLSXファイル](http://www.elsevier.com/__data/assets/excel_doc/0015/91122/title_list.xlsx)
  * タイトル、ISSN、[SNIP](http://www.journalmetrics.com/snip.php)、分野情報などを含む

* [Essential Science Indicatorsのタイトルリスト](http://ipscience-help.thomsonreuters.com/incitesLive/ESIGroup/overviewESI/scopeCoverageESI.html)
  * [XLSXファイル](http://ipscience-help.thomsonreuters.com/incitesLive/8289-TRS/version/default/part/AttachmentData/data/ESIMasterJournalList-0716015.xlsx)
  * タイトル、ISSN、分野情報を含む

* [DOAJのタイトルリスト](https://doaj.org/)
  * [CSVファイル](https://doaj.org/csv)
  * タイトル、ISSN、URL、出版社、ライセンス、その他オープンアクセスに関する情報を含む

* 各社のKBARTファイル
  * [KBART Registry](https://sites.google.com/site/kbartregistry/)
  * タイトル、ISSN、URL、オンラインでの収録範囲を含む

## ジャーナルの契約者のみに提供されるもの

* 各社のCOUNTER統計ファイル(JR1)
  * [サンプルファイル]( 
http://www.niso.org/apps/group_public/download.php/11773/CounterJR1-R4.xlsx)
  * [The COUNTER Code of Practice for e-Resources: Release 4 （COUNTERのTSVの仕様）](http://www.projectcounter.org/r4/COPR4.pdf)
  * タイトル、ISSN、ジャーナルごと・月ごとのダウンロード数を含む
  * ジャーナルのダウンロード数の統計(JR1)以外にもさまざまな統計がある（データベース、電子ブックなど）
* [Journal Citation Reports (Thonson Reuters)](https://jcr.incites.thomsonreuters.com/)
  * タイトル、ISSN、[インパクトファクター](http://ip-science.thomsonreuters.jp/ssr/impact_factor/)などを含む

# 使用するソフトウェア

* [Cygwin](https://www.cygwin.com/)
  * Ruby, SQLite3, ruby-sqlite3, curlをパッケージでインストールしておいてください
* [LibreOffice](https://ja.libreoffice.org/)
* [Java SE 8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Elasticsearch](https://www.elastic.co/products/elasticsearch)
  * ZIPファイルをダウンロードしてください

Rubyのライブラリをインストールしてください。

```sh
$ gem install library_stdnums sinatra
```

# スクリプトの実行方法

## TSVファイルのインポート
```sh
$ cd ~/erms/
$ ruby import.rb -k ./kbart/ -s scopus.tsv -e esi.tsv -d doaj.tsv -c ./counter/ -j jcr.tsv > result.tsv
```

## SQLでの集計
```sh
$ sqlite3 erms.db
sqlite> SELECT title FROM journals LIMIT 10 ORDER BY download;
```

## Elasticsearchへのインポート
```sh
$ cd ~/elasticsearch/
$ bin/elasticsearch
```

以下は別ウインドウを開いて実行します。
```sh
$ cd ~/erms/
$ sh ./import_to_elasticsearch.sh ~/erms/result.tsv
```

## Sinatraの起動（Webアプリケーションの起動）
```sh
$ cd ~/erms/
$ ruby app.rb
```

Webブラウザで http://localhost:4567 を開いてください。

# その他の図書館関係のTSVファイル

網羅的なものではありません。ほかにもあったらぜひ教えてください！

## 書誌データ
* [国立国会図書館デジタルコレクション書誌情報](http://www.ndl.go.jp/jp/aboutus/standards/opendataset.html#opendataset01)
* [全国書誌（電子書籍・電子雑誌編）TSVファイル一覧（国立国会図書館）](http://www.ndl.go.jp/jp/data/data_service/jnb/ebej_tsv.html)
* [ししょまろはんラボ](http://libmaro.kyoto.jp/?page_id=69)
  * [linkdata.org上の一覧](http://user.linkdata.org/user/libmaro/work)

## 施設データ
* [図書館及び関連組織のための国際標準識別子(ISIL)（国立国会図書館）](http://www.ndl.go.jp/jp/library/isil/index.html#list)
* [カーリル-lab](http://lab.calil.jp/lod/)

## 利用統計
* [図書館向けデジタル化資料送信サービス利用統計（国立国会図書館）](http://dl.ndl.go.jp/ja/soshin_library_stats.html)

# その他

発表内容とは直接関係ありませんが、ALAが公開している電子ブックベンダー向けのプライバシーガイドラインで、興味深い内容がありましたので紹介します。傍線は筆者によります。

* [Library Privacy Guidelines for E-book Lending and Digital Content Vendors (ALA)](http://www.ala.org/advocacy/library-privacy-guidelines-e-book-lending-and-digital-content-vendors)

> Access to Personal Data
> 
> Users should have the right to access their own personal information and contest its accuracy. Verifying accuracy helps ensure that vendor services that rely on personal user information can function properly.   Guidance on how the user can access their personal data should be clear and easy to find. <u>Patrons should also have the ability to download their personal data into an open file format such as CSV for their own use.</u>