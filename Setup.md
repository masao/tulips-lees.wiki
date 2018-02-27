※環境は Ubuntu 14.04 LTS (Trusty Tahr)

## 開発環境セットアップ

最初に Java バージョンを更新する:

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt install oracle-java9-installer
```

cf. https://medium.com/@shaaslam/how-to-install-oracle-java-9-in-ubuntu-16-04-671e598f0116

## Solr起動 + 初期設定

http://lucene.apache.org/solr/mirrors-solr-latest-redir.html から最新のバイナリ版をダウンロードして、展開する：

```
tar xvf solr-7.2.1.tgz
cd solr-7.2.1
```

続いて、設定ファイル類をコピーしてくる：

```
mkdir ../tulips-lees/solr
cp server/solr/solr.xml ../tulips-lees/solr
```

続いて、Solrサーバの起動とコアの作成：

```
./bin/solr start -s ../tulips-lees/solr
./bin/solr create -c tulips
```

続いて、Solrインデックスのフィールド設定：

```
cd tulips-lees
curl -X POST -H 'Content-type:application/json' --data-binary @solr-fields.json http://localhost:8983/api/cores/tulips/schema
```

なお、上記フィールド設定を変更する場合など、初期化が必要になった場合には、以下のコマンドを実行する:

```
curl -X POST -H 'Content-type:application/json' --data-binary @solr-fields-clean.json http://localhost:8983/api/cores/tulips/schema
curl -X POST -H 'Content-type:application/json' --data-binary @solr-fields-clean2.json http://localhost:8983/api/cores/tulips/schema
```

## インデクシング処理

```
gzip -cd outcat2010_2015.csv.gz | ruby import-csv.rb
```

なお、最終的な索引にはクエリ情報を含めたいので [[UsageAnalysis]] の処理を先に終わらせてから、すべての書誌情報のインデクシング処理を行うこと。

## サイズ確認

```
du -s solr
1205356 solr
```

おおよそ1.2GBかかる。