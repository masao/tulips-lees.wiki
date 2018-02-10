※環境は Ubuntu 14.04 LTS (Trusty Tahr)

## 開発環境セットアップ

最初に Java バージョンを更新する:

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt install oracle-java9-installer
```

cf. https://medium.com/@shaaslam/how-to-install-oracle-java-9-in-ubuntu-16-04-671e598f0116

## Solr起動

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

続いて、Solrサーバの作成：

```
./bin/solr create -c tulips -d ../tulips-lees/solr/tulips/
./bin/solr start -p 8984
```