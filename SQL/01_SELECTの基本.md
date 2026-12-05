# 01 SELECT の基本

## なぜ SQL を覚えるか

- 「画面ではこう出るが、本当はどうなっているか」を確かめるには、DB の中を直接見るのがいちばん確か。
- 画面を何度も操作して調べるより、SQL を 1 本書く方が速く、件数や漏れもはっきりする。
- `SELECT`（見るだけ）なら、データを変えないので、調べるときに安心して使える。

## 形

```sql
SELECT 列1, 列2        -- 何を出すか
FROM 表                -- どの表から
WHERE 条件             -- どの行を
ORDER BY 列 DESC       -- どの順で（DESC は大きい順）
LIMIT 10;              -- 何件まで
```

例：2026 年の予約を、新しい順に 10 件

```sql
SELECT id, reserve_date, user_name
FROM reservations
WHERE reserve_date >= '2026-01-01'
ORDER BY reserve_date DESC
LIMIT 10;
```

## WHERE でよく使う物

| 書き方 | 意味 |
|---|---|
| `a = 1` | 等しい |
| `a <> 1` | 等しくない |
| `a IN (1, 2, 3)` | どれかに当たる |
| `a BETWEEN 1 AND 10` | 1 以上 10 以下 |
| `name LIKE '山%'` | 「山」で始まる（`%` は何文字でもよい） |
| `a IS NULL` | 値が無い（`a = NULL` とは書かない） |

## 書く順と動く順は違う

書く順：SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT

DB が動く順：**FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT**

- そのため、SELECT で付けた別名（`AS`）は、WHERE では使えない（WHERE の時点ではまだ無い）。

## 調べるときのコツ

- まず `SELECT COUNT(*)` で件数を見てから、中身を出す。
- 大きな表は `LIMIT` を付けて、少しずつ見る。
