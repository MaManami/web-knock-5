# 53. レコードの追加・検索
INSERT INTO文でデータを追加し，SELECT文で検索すること．

---

### スクリーンショット
<img src="kekka53.png" width="700" alt="スクショ">\

---

#### レコードを追加する `INSERT INTO` 
```
INSERT INTO items (name, price) VALUES ('りんご', 150);
INSERT INTO items (name, price) VALUES ('みかん', 120);
```
今回は2行追加

#### 全てのレコードを検索・表示 `SELECT`
```
SELECT * FROM items;
```
`items` テーブルの中のすべての列（*）を取り出して表示する。

#### （補足）条件付き検索 `SELECT ... WHERE`
```
SELECT name, price FROM items WHERE price >= 150;
```
`items`テーブルから`name`と`price`の列だけを選び、さらに`price`が 150 以上のものだけを絞り込んで表示する。


