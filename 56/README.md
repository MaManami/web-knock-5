# 56. Node.jsからデータベースに接続
Node.jsのSQLiteライブラリ（node:sqlite または better-sqlite3）を用いて，データベースに接続し，テーブル一覧を取得して表示すること．

---

#### ソースコード（index.js)
```
const { DatabaseSync } = require("node:sqlite");

// sample.db に接続する
const db = new DatabaseSync("./sample.db");

// テーブル一覧を取得する
const rows = db
  .prepare("SELECT name FROM sqlite_master WHERE type = 'table' AND name NOT LIKE 'sqlite_%'")
  .all();

// 取得したテーブル一覧を表示する
console.log("テーブル一覧:", rows);

// データベース接続を閉じる
db.close();
```

### スクリーンショット
<img src="kekka56.png" width="700" alt="スクショ">
