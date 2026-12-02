# 56. Node.jsからデータベースに接続
Node.jsのSQLiteライブラリ（node:sqlite または better-sqlite3）を用いて，データベースに接続し，テーブル一覧を取得して表示すること．

---

### ソースコード（index.js)

DatabaseSync を読み込む

```
const { DatabaseSync } = require("node:sqlite");
```

sample.db に接続する

```
const db = new DatabaseSync("./sample.db");
```

SQLite がテーブル情報を管理する内部テーブル`sqlite_master`から、種別が 'table' の名前（name）を取り出す。\
`AND name NOT LIKE 'sqlite_%' `を使ってSQLite 内部の自動管理テーブル（`sqlite_sequence` など）を除外し、自分が作ったテーブルを見やすくした。

```
const rows = db
  .prepare("SELECT name FROM sqlite_master WHERE type = 'table' AND name NOT LIKE 'sqlite_%'")
  .all();
```

取得したテーブル一覧を表示する

```
console.log("テーブル一覧:", rows);
```

データベース接続を閉じる

```
db.close();
```

---

### スクリーンショット
<img src="kekka56.png" width="700" alt="スクショ">
「 `items` `sqlite_master`という名前のテーブルが1つ見つかりました」ということを表している
