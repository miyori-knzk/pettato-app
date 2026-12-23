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

| 流れ           | まとまり                          | 実物の場所                                                                                           | 置くもの                                                                                           |
| :------------- | :-------------------------------- | :--------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------- |
| 自分で書く画面 | ルート                            | `routes/web.php`                                                                                     | URI とコントローラーを結ぶ設定                                                                     |
| 自分で書く画面 | ミドルウェア                      | Laravel の標準の `auth`（自分では置かない）                                                          | ログインしているかを調べる仕組み。切れていたら、メッセージを出さずにログイン画面に移す（Q-104）    |
| 自分で書く画面 | コントローラー                    | `app/Http/Controllers/`                                                                              | 画面ごとの、受け付けて返すクラス                                                                   |
| 自分で書く画面 | FormRequest                       | `app/Http/Requests/`                                                                                 | 入力チェックのクラス                                                                               |
| 自分で書く画面 | Policy                            | `app/Policies/`                                                                                      | 自分の家族のデータかを調べるクラス（認可）                                                         |
| Fortify の画面 | Fortify（ルート・コントローラー） | パッケージの中。設定は `config/fortify.php`、画面の指定は `app/Providers/FortifyServiceProvider.php` | ログイン・ログアウト・ユーザー登録・パスワード再設定のルートとコントローラー（Fortify が用意する） |
| Fortify の画面 | Action                            | `app/Actions/Fortify/`                                                                               | ユーザー登録とパスワード再設定の、入力チェックと処理のクラス                                       |
| 両方           | モデル                            | `app/Models/`                                                                                        | データと、できることを持つクラス（`docs/class-diagram.md`）                                        |
| 両方           | ビュー                            | `resources/views/`                                                                                   | 画面の Blade                                                                                       |
| タイマー       | タイマー                          | `app/Console/Kernel.php`                                                                             | どの時刻に何を動かすかの登録                                                                       |
| タイマー       | コマンド                          | `app/Console/Commands/`                                                                              | ポイント累積（F-11）・メール送信（F-10）・ポイントのリセット（F-12）のコマンド                     |
| タイマー       | Mailable                          | `app/Mail/`                                                                                          | メールの中身（あて先・件名・本文）を作るクラス                                                     |
| タイマー       | メールの見た目                    | `resources/views/`                                                                                   | メールの本文の Blade                                                                               |

## 描かなかったもの

| 描かなかったもの                 | 理由                                                                      |
| :------------------------------- | :------------------------------------------------------------------------ |
| サービスクラス                   | できることを、すべてモデルに置いたため（`docs/class-diagram.md`）         |
| 例外の扱い（Laravel の Handler） | 思いがけないエラーは、Laravel の標準のエラー画面のままにするため（Q-105） |
