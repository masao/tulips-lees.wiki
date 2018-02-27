## フィルタリング

まず、アクセスログファイルを access_logs ディレクトリに配置したうえで、以下の基本的なフィルタリングを行う：

* Botアクセスの除去
* 画像, CSS, JavaScript, RSSファイル等へのリクエストの除去

```bash
for f in access_logs/access_log-201*; do echo $f; gzip -cd $f | ./filtering-logs.rb |bzip2 -9 > filtered_logs/`basename $f .gz`.bz2; done
```

## セッション抽出

続いて、セッション抽出を行う（sessionsディレクトリ）：

```bash
for f in filtered_logs/*; do echo $f; bzcat $f | ./ext-session.rb | bzip2 -9 > sessions/`basename $f`; done
```

続いて、セッション内のアクセス文献およびクエリの一覧を得る（session-idsディレクトリ）：

```bash
for f in sessions/*; do echo $f; bzcat $f | ./ext-session-ids.rb > session-ids/`basename $f .bz2`; done
```

## 索引付け

LevelDBのKVSストアに文献単位のアクセス回数を索引付けしておく：

```bash
./indexing-logs.rb session-ids/*
```

索引付けされたデータは usage.db （閲覧回数）および query.db （発行クエリ） の各ディレクトリとして保存される。