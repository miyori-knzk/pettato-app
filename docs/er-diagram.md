# petattoアプリ ER図

`docs/concept.md` のエンティティと関係を図にしたもの。

## ER図

```mermaid
erDiagram
    users {
        bigint id PK
        string login_id UK "userID"
        string email UK "メールアドレス"
        string password "パスワード"
    }
    children {
        bigint id PK
        bigint user_id FK "ユーザー"
        string name "名前"
        string gender "性別"
        int points "今のポイント"
    }
    tasks {
        bigint id PK
        bigint user_id FK "ユーザー"
        string name "名前"
    }
    mail_recipients {
        bigint id PK
        bigint user_id FK "ユーザー"
        string email "メールアドレス"
    }
    assignments {
        bigint id PK
        bigint child_id FK "子供"
        bigint task_id FK "やること"
        string period "朝か夜か"
    }
    checks {
        bigint id PK
        bigint assignment_id FK "割り当て"
        date checked_on "日付"
    }

    users ||--o{ children : "持つ"
    users ||--|{ mail_recipients : "持つ"
    users ||--o{ tasks : "持つ"
    children ||--o{ assignments : "持つ"
    tasks ||--o{ assignments : "持つ"
    assignments ||--o{ checks : "持つ"
```

## テーブルの名前

Laravel の決まりに合わせて、英語の複数形にする。

| テーブル | エンティティ |
| :--- | :--- |
| `users` | ユーザー |
| `children` | 子供 |
| `tasks` | やること |
| `mail_recipients` | メール送信先 |
| `assignments` | 割り当て |
| `checks` | チェックの記録 |

## 記号の読み方

| 記号 | 意味 |
| :--- | :--- |
| `\|\|` | 必ず1つ |
| `o{` | 0個以上 |
| `\|{` | 1個以上 |
| PK | その行を見分ける番号 |
| FK | ほかのテーブルの行を指す番号 |
| UK | 同じ値を2つ入れられない |

## 図に書けない決まり

| 対象 | 決まり | 根拠 |
| :--- | :--- | :--- |
| 子供 | 1つのユーザーに5人まで | request |
| メール送信先 | 1つのユーザーに2件まで。1件目はユーザー登録のメールアドレス。同じメールアドレスは入れられない | request・Q-45・Q-87・Q-94 |
| やること | 1つのユーザーの中で、まったく同じ名前は入れられない | Q-85 |
| 割り当て | 1人の子供に、朝・夜それぞれ10個まで | Q-44 |
| 割り当て | 子供・やること・朝か夜かの組が同じものは、2つ入れられない | 全部できたかを正しく数えるため |
| チェックの記録 | 割り当て・日付の組が同じものは、2つ入れられない | 全部できたかを正しく数えるため |
| チェックの記録 | 割り当てが消えたら、一緒に消える | Q-95 |

## 列の名前

userID の列は `login_id` にする。「どのユーザーのものか」を指す `user_id` と紛らわしいため。画面に出す名前は「userID」のまま変えない。
