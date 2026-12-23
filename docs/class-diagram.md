# petattoアプリ クラス図

アプリの中で、データを持つクラス（モデル6つと enum 2つ）を描く。コントローラー・FormRequest・Policy・コマンド・メールのクラスは、ここには描かない。

## 読み方

クラスの箱は、上から次の3段になっている。

| 段     | 書くもの                                                                                                                                       |
| :----- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| 上     | クラス名                                                                                                                                       |
| 真ん中 | クラスの持つデータ（テーブルの列。`docs/table-definitions.md`）。`id`・`created_at`・`updated_at` と、相手を指す列（`user_id` など）は書かない |
| 下     | クラスのできること（メソッド）                                                                                                                 |

型は書かない。

| 記号              | 意味                               |
| :---------------- | :--------------------------------- |
| `"1" --> "*"`     | 1つのものが、いくつも持つ（1対多） |
| `..>`             | その値を使う（enum）               |
| `<<enumeration>>` | 決まった値の中から選ぶもの（enum） |

## クラス図

```mermaid
classDiagram
    class User {
        login_id
        email
        password
        children()
        tasks()
        mailRecipients()
    }

    class Child {
        name
        gender
        points
        user()
        assignments()
        addPoint()
        isAllDone()
        resetAllPoints()
    }

    class Task {
        name
        user()
        assignments()
        isAssigned()
    }

    class MailRecipient {
        email
        user()
    }

    class Assignment {
        period
        child()
        task()
        checks()
        toggleCheck()
    }

    class Check {
        checked_on
        assignment()
    }

    class Gender {
        <<enumeration>>
        Boy
        Girl
    }

    class Period {
        <<enumeration>>
        Morning
        Night
        current()
    }

    User "1" --> "*" Child
    User "1" --> "*" Task
    User "1" --> "*" MailRecipient
    Child "1" --> "*" Assignment
    Task "1" --> "*" Assignment
    Assignment "1" --> "*" Check
    Child ..> Gender
    Assignment ..> Period
```

## クラスの一覧

| クラス        | 意味                                 | テーブル             |
| :------------ | :----------------------------------- | :------------------- |
| User          | ユーザー（家族のアカウント）         | `users`              |
| Child         | 子供                                 | `children`           |
| Task          | やること                             | `tasks`              |
| MailRecipient | メール送信先                         | `mail_recipients`    |
| Assignment    | 割り当て                             | `assignments`        |
| Check         | チェックの記録                       | `checks`             |
| Gender        | 性別（enum）。`boy`・`girl`          | `children.gender`    |
| Period        | 朝か夜か（enum）。`morning`・`night` | `assignments.period` |

持つデータの意味は、`docs/table-definitions.md` にある。

## できることの一覧

| クラス        | できること         | 意味                                           | 使う機能         |
| :------------ | :----------------- | :--------------------------------------------- | :--------------- |
| User          | `children()`       | その家族の子供を返す                           | リレーション     |
| User          | `tasks()`          | その家族のやることを返す                       | リレーション     |
| User          | `mailRecipients()` | その家族のメール送信先を返す                   | リレーション     |
| Child         | `user()`           | その子供の家族（ユーザー）を返す               | リレーション     |
| Child         | `assignments()`    | その子供の割り当てを返す                       | リレーション     |
| Child         | `addPoint()`       | ポイントを1足す                                | F-11             |
| Child         | `isAllDone()`      | その日の朝（夜）のやることが全部できたか調べる | F-10・F-11・F-17 |
| Child         | `resetAllPoints()` | 全員のポイントを0にする                        | F-12             |
| Task          | `user()`           | そのやることの家族（ユーザー）を返す           | リレーション     |
| Task          | `assignments()`    | そのやることの割り当てを返す                   | リレーション     |
| Task          | `isAssigned()`     | だれかに割り当てているか調べる                 | F-07（Q-98）     |
| MailRecipient | `user()`           | その送信先の家族（ユーザー）を返す             | リレーション     |
| Assignment    | `child()`          | その割り当ての子供を返す                       | リレーション     |
| Assignment    | `task()`           | その割り当てのやることを返す                   | リレーション     |
| Assignment    | `checks()`         | その割り当てのチェックの記録を返す             | リレーション     |
| Assignment    | `toggleCheck()`    | 今日の印を付ける・外す                         | F-04             |
| Check         | `assignment()`     | そのチェックの記録の割り当てを返す             | リレーション     |
| Period        | `current()`        | 今が朝か夜かを返す。時間外なら何も返さない     | F-14・F-18       |
