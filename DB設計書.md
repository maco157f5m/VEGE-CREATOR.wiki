## スキーマ定義
###　ユーザー
| 論理名称 | 物理名称 | データ型 | 制約・その他 | デフォルト値 |
| ---- | ---- | ---- | ---- | ---- |
| ID | ID | 数値型 | 一意 | 0001（プレースホルダーに入る内容のイメージ） |
| ユーザー名 | NAME | 固定長文字列型 | NOT NULL請託 | 山田　花子（プレースホルダーに入る内容のイメージ）  |
| メールアドレス | EMAIL | 固定長文字列型 | NOT NULL請託 | xxxx@xxx.com |
| パスワード | PASSWD | 固定長文字列型 | NOT NULL請託 | 1234a5B6（ |
| 野菜個数 | NUMBER_OF_VEGETABLE | 数値型 | NOT NULL請託 / unsigned | 1 |
| グレード | GRADE | 数値型 | NOT NULL請託 / unsigned | 1 |
password：大文字小文字区別 / 英数字ミックス必須

###　野菜
| 論理名称 | 物理名称 | データ型 | 制約・その他 | デフォルト値 |
| ---- | ---- | ---- | ---- | ---- |
| ID | TD | TD | TD | TD |
| 名称 | TD | TD | TD | TD |
| ジャンル | TD | TD | TD | TD |
| シーズン | TD | TD | TD | TD |
| 種植え | TD | TD | TD | TD |
| 苗植え | TD | TD | TD | TD |
| 剪定 | TD | TD | TD | TD |
| 肥料 | TD | TD | TD | TD |
| 収穫 | TD | TD | TD | TD |

###　カレンダー（ライブラリで運用できるのであれば不要）
| 論理名称 | 物理名称 | データ型 | 制約・その他 | デフォルト値 |
| ---- | ---- | ---- | ---- | ---- |
| ID | TD | TD | TD | TD |
| ID | TD | TD | TD | TD |

#### ユーザーの所有野菜
| 論理名称 | 物理名称 | データ型 | 制約・その他 | デフォルト値 |
| ---- | ---- | ---- | ---- | ---- |
| ユーザーID | TD | TD | TD | TD |
| 野菜ID | TD | TD | TD | TD |
| 種植え | TD | TD | TD | TD |
| 苗植え | TD | TD | TD | TD |
| 剪定 | TD | TD | TD | TD |
| 肥料 | TD | TD | TD | TD |
| 収穫 | TD | TD | TD | TD |
| 収穫済み（フラグ） | TD | TD | TD | TD |

## ER図
```mermaid
erDiagram

  users ||--o{ ownedVegetables : "野菜を登録すると作られる"
  ownedVegetables ||--|{ vegetables: ""
  users ||--o{ calendar : "野菜を登録すると作られる"
  ownedVegetables ||--o{ calendar: "野菜を登録すると作られる"
  vegetables ||--o{ calendar: "リテンションする"



  users {
    bigint id PK
    string name "ユーザー名"
    timestamp created_at
    timestamp deleted_at
  }

  vegetables {
    bigint id PK
    references user FK
    string title "投稿タイトル"
    text content "投稿内容"
    timestamp created_at
    timestamp deleted_at
  }

  calendar {
    bigint id PK
    references post FK
    references user FK
    text content "コメント内容"
    timestamp created_at
    timestamp deleted_at
  }

  ownedVegetables {
    bigint id PK
    references post FK
    references user FK
    text content "コメント内容"
    timestamp created_at
    timestamp deleted_at
  }

```