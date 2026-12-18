# DB設計書

## 1. 概要

MySQL（データを保存する仕組み）に `todos` テーブル（表）を1つ設ける。1行が1件のやることに対応する。

## 2. カラム一覧と要件の対応

カラムは表の列、主キーは各行を一意に見分ける項目、NULLは値がない状態を表す。

| カラム | 型 | NULL | 既定値・設定 | 対応する要件 |
|---|---|---|---|---|
| `id` | BIGINT | 不可 | 主キー、自動採番 | 各件の識別、編集・削除対象の特定、操作記録 |
| `title` | VARCHAR(255) | 不可 | なし | やることの必須入力、一覧表示、部分一致検索 |
| `detail` | VARCHAR(255) | 可 | NULL | 任意のメモ |
| `category` | VARCHAR(255) | 不可 | なし | 必須のジャンル選択、一覧表示、完全一致検索 |
| `priority` | INT | 不可 | 2 | 優先度。1＝高、2＝中、3＝低 |
| `due_date` | DATE | 可 | NULL | 任意の期限、期限順の並び替え |
| `completed` | BOOLEAN | 不可 | FALSE（未完了） | 完了状態。0＝未完了、1＝完了 |
| `created_at` | DATETIME | 不可 | 登録時に現在日時 | 登録日時をMySQLが自動記録 |
| `updated_at` | DATETIME | 不可 | 登録時・変更時に現在日時 | 最終更新日時をMySQLが自動記録 |

## 3. CREATE TABLE文

次は表を作成するためのSQL（データベースへの命令）であり、この設計書に記載するものです。

```sql
CREATE TABLE todos (
    id BIGINT NOT NULL AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    detail VARCHAR(255) DEFAULT NULL,
    category VARCHAR(255) NOT NULL,
    priority INT NOT NULL DEFAULT 2,
    due_date DATE DEFAULT NULL,
    completed BOOLEAN NOT NULL DEFAULT FALSE,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (id)
);
```

## 4. 入力と検索の扱い

ジャンルは「デザイン」「マーケティング」「プログラミング」「資格」「就職活動」から選ぶ。やること、ジャンル、優先度は入力必須とし、やること・メモは255文字以内とする。半角・全角の空白だけの必須入力は空として扱う。これらの入力確認はアプリ側で行う。優先度の既定値は2だが、登録画面では最初は未選択とし、選択を必須とする。

検索は `title` の部分一致と `category` の完全一致で行い、どちらも指定しないときは絞り込まない。並び替えは `due_date` を使い、初期状態は期限が近い順とする。期限がない行の並び位置や同日期限の順序は、元の仕様では指定されていない。

## 5. 自動設定と記録

`id`、`created_at`、`updated_at` は入力画面に表示しない。`updated_at` は行の内容が実際に変更されたときにMySQLが更新する。登録・編集・削除の記録には操作の種類と `id` を残し、`title` と `detail` の内容は残さない。記録用のテーブルは作らない。
