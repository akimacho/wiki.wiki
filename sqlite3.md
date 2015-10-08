# コマンド

## テーブル一覧

`.tables`

## スキーマ

```
sqlite> .schema
CREATE TABLE "tasks" ("id" INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL, "name" varchar NOT NULL, "content" text NOT NULL, "status" integer DEFAULT 0 NOT NULL, "created_at" datetime, "updated_at" datetime);
```

```
sqlite> .headers ON
sqlite> .mode columns
sqlite> PRAGMA table_info(tasks);
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           id          INTEGER     1                       1
1           name        varchar     1                       0
2           content     text        1                       0
3           status      integer     1           0           0
4           created_at  datetime    0                       0
5           updated_at  datetime    0                       0
```