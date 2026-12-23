# petattoアプリ 層の構造

リクエストやタイマーの処理が、アプリの中のどの層を通るかを描く。層の名前と役割だけを書き、コントローラーなどのクラスの名前は、ルーティング（`docs/routing.md`）を決めるときに決める。

ログイン・ログアウト・ユーザー登録・パスワード再設定は、Laravel Fortify で作る（まだ入れていない）。Fortify は、これらのルートとコントローラーを用意するパッケージで、画面（Blade）は自分で書く。

## 層の図

```mermaid
flowchart LR
    browser([ブラウザ<br>子供・親])
    timer([タイマー<br>cron])
    db[(MySQL)]
    mailserver([メールサーバー])

    subgraph own [自分で書く画面]
        route[ルート] --> middleware[ミドルウェア<br>ログインしているか] --> controller[コントローラー] --> request[FormRequest<br>入力チェック] --> policy[Policy<br>認可]
    end

    subgraph fortify [Fortify の画面<br>ログイン・ログアウト・ユーザー登録・パスワード再設定]
        fortifyController[Fortify<br>ルート・コントローラー] --> action[Action<br>入力チェックと処理]
    end

    subgraph timerFlow [タイマーの流れ]
        command[コマンド<br>F-10・F-11・F-12] --> mailable[Mailable<br>メールの中身]
        mailable --> mailView[メールの見た目<br>Blade]
    end

    browser --> route
    browser --> fortifyController
    policy --> model[モデル]
    action --> model
    model --> db
    controller --> view[ビュー<br>Blade]
    fortifyController --> view
    view --> browser

    timer --> command
    command --> model
    mailable --> mailserver
    fortifyController -- 再設定のメール --> mailserver
```

- 矢印は呼ぶ向き。返事の向きは描かない。ビュー → ブラウザ だけは、画面を返す向き
- 画面の流れは2つある。自分で書く画面と、Fortify が用意する画面。どちらも、最後はビュー（Blade）で画面を返す
- タイマーの流れは、画面がない。時刻が来たらコマンドが動き、モデルを使ってポイントを足したり、メールを送ったりする

## 層の一覧

| 流れ           | 層                                | 役割                                                                                                                                      | 置く場所                                                                                             | 決めごとの在りか                                                                          |
| :------------- | :-------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------- |
| 自分で書く画面 | ルート                            | URI とコントローラーを結ぶ                                                                                                                | `routes/web.php`                                                                                     | `docs/routing.md`（まだ無い）                                                             |
| 自分で書く画面 | ミドルウェア                      | ログインしているかを調べる。切れていたら、メッセージを出さずにログイン画面に移す（Q-104）。認可（だれが何をできるか）は、ここでは行わない | Laravel の標準の `auth`                                                                              | `docs/error-handling.md`                                                                  |
| 自分で書く画面 | コントローラー                    | リクエストを受け付けて、返す。複雑な処理はモデルに任せる                                                                                  | `app/Http/Controllers/`                                                                              | `docs/routing.md`（まだ無い）                                                             |
| 自分で書く画面 | FormRequest                       | 入力チェック。コントローラーの処理の前に動く                                                                                              | `app/Http/Requests/`                                                                                 | `docs/screen-input-checks.md`・`docs/messages.md`・`docs/validation-rules.md`（まだ無い） |
| 自分で書く画面 | Policy                            | 認可。自分の家族のデータかを調べる。コントローラーの `$this->authorize()` で使う                                                          | `app/Policies/`                                                                                      | `docs/permission-matrix.md`（まだ無い）                                                   |
| Fortify の画面 | Fortify（ルート・コントローラー） | ログイン・ログアウト・ユーザー登録・パスワード再設定を受け付けて、返す。ログインの失敗の回数の制限（Q-76）も行う                          | パッケージの中。設定は `config/fortify.php`、画面の指定は `app/Providers/FortifyServiceProvider.php` | `docs/use-cases.md`（UC-01・UC-02・UC-03・UC-13）                                         |
| Fortify の画面 | Action                            | ユーザー登録とパスワード再設定の、入力チェックと処理。Fortify の画面だけは、入力チェックを FormRequest ではなくここに書く                 | `app/Actions/Fortify/`                                                                               | `docs/screen-input-checks.md`・`docs/messages.md`                                         |
| 両方           | モデル                            | データと、できること                                                                                                                      | `app/Models/`                                                                                        | `docs/class-diagram.md`・`docs/table-definitions.md`                                      |
| 両方           | ビュー                            | 画面                                                                                                                                      | `resources/views/`                                                                                   | `docs/screen-items.md`                                                                    |
| タイマー       | タイマー                          | cron が毎分 `schedule:run` を呼ぶ。どの時刻に何を動かすかを登録する                                                                       | `app/Console/Kernel.php`                                                                             | `docs/state-transitions.md`                                                               |
| タイマー       | コマンド                          | ポイント累積（F-11）・メール送信（F-10）・ポイントのリセット（F-12）                                                                      | `app/Console/Commands/`                                                                              | `docs/sequence-diagrams.md`・`docs/error-handling.md`                                     |
| タイマー       | Mailable                          | メールの中身（あて先・件名・本文）を作る                                                                                                  | `app/Mail/`                                                                                          | `docs/sequence-diagrams.md`（UC-10）                                                      |
| タイマー       | メールの見た目                    | メールの本文                                                                                                                              | `resources/views/`                                                                                   | －                                                                                        |

## 描かなかったもの

| 描かなかったもの                 | 理由                                                                      |
| :------------------------------- | :------------------------------------------------------------------------ |
| サービスクラス                   | できることを、すべてモデルに置いたため（`docs/class-diagram.md`）         |
| 例外の扱い（Laravel の Handler） | 思いがけないエラーは、Laravel の標準のエラー画面のままにするため（Q-105） |
