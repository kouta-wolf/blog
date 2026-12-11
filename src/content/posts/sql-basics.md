---
title: "SQL学習シリーズ：基本構文をまとめてみた"
date: 2026-12-11
category: "学習ノート"
tags: ["SQL", "学習ノート"]
---

## はじめに

データベースはアプリの基本です。
その上でデータベースを操作するSQLは非常に大事な言語となります。
というわけで自分なりにまとめたSQLのSELECTをまとめてみました。

前提としてPostgreSQLを想定していますが、SELECTはそこまで差異はないはずです。
またSQL実行におけるデータの具体例は出しません

## SELECT句

```sql
-- 基本形 SELECT カラム名 FROM テーブル名;
SELECT name FROM users;
SELECT * FROM users; -- *は全て。全カラムの取得

-- カラムに名前をつける
SELECT name AS 名前, age AS 年齢 FROM users;

-- 重複除去(DISTINCT) 部署名一覧を表示する時に重複を避けるなどに使用
SELECT DISTINCT category FROM users;

-- 集約関数 複数行の値をまとめて1つの値にする関数
-- 集約関数は単独で使うかGROUP BYとセットで使う(通常カラムと集約関数を混在させるとエラーになる)
SELECT COUNT(*) FROM users; -- 件数
SELECT MAX(age) FROM users; -- 最大値
SELECT MIN(age) FROM users; -- 最小値
SELECT AVG(age) FROM users; -- 平均
SELECT SUM(age) FROM users; -- 合計

SELECT department, MAX(salary) FROM users GROUP BY department;

-- 計算式 これがあるためカラムに計算結果を入れない
SELECT price * quantity AS total FROM orders;

-- CASE式で条件分岐を使うことができる
SELECT name,
  CASE
	 WHEN age >= 20 THEN '成人'
	 ELSE '未成年'
  END AS status
FROM users;

-- 文字列関数
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM users; -- CONCATで文字列結合
SELECT UPPER(name), LOWER(name) FROM users;
```

## WHERE句

演算子を使った検索条件を指定して、テーブルデータと重なる部分を抽出します
ベン図で例えるなら`A ∩ B`みたいな感じです

```sql
-- 基本形 FROMの後にWHERE
SELECT * FROM users WHERE age >= 20;
```

| 演算子 | 意味    | 演算子             | 意味                             |
| --- | ----- | --------------- | ------------------------------ |
| =   | 等しい   | AND             | かつ                             |
| >   | 大きい   | OR              | または                            |
| >=  | 以上    | BETWEEN a AND b | a以上b以下                         |
| <   | 小さい   | IN              | いずれかを含む(まとめて指定する時に良い。ORの代わり)   |
| <=  | 以下    | LIKE            | 文字列の1ぶとを含むパターン(%は0文字、_は任意の1文字) |
| !=  | 等しくない | IS NULL         | NULL値のフィールド                    |
|     |       | IS NOT NULL     | 値のあるフィールド                      |


### 性質

`WHERE`句は論理的な実行順は`FROM`句の次です。これにより`WHERE`句は2つの特徴があります。

- `GROUP BY`が行われる前に不要な行をはじくため`GROUP BY`処理の対象となる行数を減らせる
- インデックスを使った絞り込みが可能

## ORDER BY句

未指定の場合SQLの並び順に保証が無いため並び順が重要な場合に使用されます。
`ORDER BY`の後に明示しない場合はASC(昇順)処理がされます。

```sql
-- 基本形
SELECT name, age FROM users ORDER BY age DESC;
```

またORDER BY句は`,`の使用で複数条件を入れられます。

```sql
SELECT id, name, age FROM users ORDER BY id, age DESC;
```

## LIMIT句

SQLでの出力レコード数を制限します。
基本的に全てのデータを取得すると負荷が高くなるため、明示しなければ暗黙的に`LIMIT 1000;`がある場合があります。

```sql
-- 基本形
SELECT name, age FROM users where age >= 20 ORDER BY id LIMIT 10; -- レコード数を10に抑える
```

## GROUP BY句

データの集約に使われます。

```sql
-- 基本形
SELECT company, COUNT(DISTINCT name) FROM users GROUP BY company;
```

基本的に表示するカラムが集約されている必要があります。そのためSELECT内にまとめられないカラムがある場合エラーを起こします。
まとめたい場合はGROUP BYに集約関数以外のカラムも記載するようにしてください。

## HAVING句

集約したことに対してのさらなる条件の付与が目的です。

```sql
-- 基本形
SELECT company, COUNT(DISTINCT name) FROM users GROUP BY company HAVING COUNT(name) > 2;
```

## JOIN句

単一テーブルだけでなく複数テーブルを組み合わせた処理も可能にします。

テーブル設計によりますが第三正規化と呼ばれるところまでテーブルを分散させると、例えばusersテーブルのカラム名には部署名ではなく部署idのみが書かれるようになります。

全て単一のテーブルに書けばいいという設計は、部署名が変わるとその部署に所属するusers全てを変更する処理が発生するため、現実的に悪手です。
ただusersテーブル単体だけで抽出した場合、部署名等はidで表示されるため分かりづらいものとなります。

そこで`JOIN`句を使い、テーブルの合体を行います。

```sql
-- 基本形
SELECT users.name, category.name FROM users INNER JOIN category ON users.user_id = category.user_id;
```

- id等でそれぞれidを紐づける
- カラム名は同じ名前の場合があるためどのテーブルか明示する
- FROM句内でテーブル名が長い場合は`AS`句で短縮ができる

そして`INNER JOIN`と同じくらい使う`LEFT JOIN`ですが、`A ∩ B`が`INNER JOIN`だとすれば、`A`が`LEFT JOIN`になります。
また`LEFT JOIN`と`LEFT OUTER JOIN`に違いはありません。

## さいごに

実際のところSQLを書けるようになるなら自分で書いてみる他ありません。
PostgreSQLでもサンプルデータはありますし、それを元に練習用のWebアプリなんかも有志の方が作っているのでそれを元に練習するのが一番です。
