# petattoアプリ ルーティング

URI・ルート名・コントローラーと、それぞれの認証・認可をまとめる。

## 列の意味

| 列             | 意味                                                                                                                                                            |
| :------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| メソッド       | HTTP のメソッド（GET・POST・PUT・DELETE）                                                                                                                       |
| URI            | 開く・送る先                                                                                                                                                    |
| ルート名       | `route()` で使う名前。Laravel の標準（resource）の付け方にそろえる                                                                                              |
| コントローラー | コントローラー名とメソッド名。Fortify が用意するものは「（Fortify）」と添える                                                                                   |
| 認証           | ログインが要るか。`auth` はログインが要る（していなければログイン画面に移る・Q-108）。`guest` はログインしていない人だけ（していればチェック画面に移る・Q-107） |
| 認可           | Policy の名前とメソッド。自分の家族のデータかを調べる（`docs/permission-matrix.md`）。認可が無いものは「－」                                                    |
| 機能           | F-xx（`docs/feature-list.md`）                                                                                                                                  |

## Fortify が用意するルート

| メソッド | URI                       | ルート名           | コントローラー                                      | 認証    | 認可 | 機能 |
| :------- | :------------------------ | :----------------- | :-------------------------------------------------- | :------ | :--- | :--- |
| GET      | `/login`                  | `login`            | `AuthenticatedSessionController@create`（Fortify）  | `guest` | －   | F-02 |
| POST     | `/login`                  | `login.store`      | `AuthenticatedSessionController@store`（Fortify）   | `guest` | －   | F-02 |
| POST     | `/logout`                 | `logout`           | `AuthenticatedSessionController@destroy`（Fortify） | `auth`  | －   | F-03 |
| GET      | `/register`               | `register`         | `RegisteredUserController@create`（Fortify）        | `guest` | －   | F-01 |
| POST     | `/register`               | `register.store`   | `RegisteredUserController@store`（Fortify）         | `guest` | －   | F-01 |
| GET      | `/forgot-password`        | `password.request` | `PasswordResetLinkController@create`（Fortify）     | `guest` | －   | F-13 |
| POST     | `/forgot-password`        | `password.email`   | `PasswordResetLinkController@store`（Fortify）      | `guest` | －   | F-13 |
| GET      | `/reset-password/{token}` | `password.reset`   | `NewPasswordController@create`（Fortify）           | `guest` | －   | F-13 |
| POST     | `/reset-password`         | `password.update`  | `NewPasswordController@store`（Fortify）            | `guest` | －   | F-13 |

- パスワード再設定の4つ（F-13）は、段階7で使えるようにする（`docs/feature-list.md`「実装の順序」）。それまでは、Fortify の設定（`config/fortify.php` の `features`）で外しておく
- ログインした後の移る先は `/`（チェック画面・Q-26）、ユーザー登録の後の移る先は `/menu`（親用メニュー画面・Q-22）
- URI とルート名は、Fortify の版によって変わることがある。Fortify を入れた後に `./vendor/bin/sail artisan route:list` で確かめ、違っていたらこの表を直す

## 自分で書くルート

| メソッド | URI                                | ルート名                      | コントローラー                    | 認証   | 認可                                   | 機能                         |
| :------- | :--------------------------------- | :---------------------------- | :-------------------------------- | :----- | :------------------------------------- | :--------------------------- |
| GET      | `/`                                | `check`                       | `CheckController@index`           | `auth` | `ChildPolicy@view`（`?child=` の子供） | F-14・F-16・F-17・F-19・F-20 |
| POST     | `/assignments/{assignment}/check`  | `assignments.check`           | `CheckController@toggle`          | `auth` | `AssignmentPolicy@check`               | F-04・F-18                   |
| GET      | `/menu`                            | `menu`                        | `MenuController@index`            | `auth` | －                                     | －                           |
| GET      | `/children`                        | `children.index`              | `ChildController@index`           | `auth` | －                                     | F-25                         |
| GET      | `/children/create`                 | `children.create`             | `ChildController@create`          | `auth` | －                                     | F-08                         |
| POST     | `/children`                        | `children.store`              | `ChildController@store`           | `auth` | －                                     | F-08                         |
| GET      | `/children/{child}/edit`           | `children.edit`               | `ChildController@edit`            | `auth` | `ChildPolicy@update`                   | F-22・F-09                   |
| PUT      | `/children/{child}`                | `children.update`             | `ChildController@update`          | `auth` | `ChildPolicy@update`                   | F-22                         |
| DELETE   | `/children/{child}`                | `children.destroy`            | `ChildController@destroy`         | `auth` | `ChildPolicy@delete`                   | F-09                         |
| GET      | `/tasks`                           | `tasks.index`                 | `TaskController@index`            | `auth` | －                                     | F-24                         |
| GET      | `/tasks/create`                    | `tasks.create`                | `TaskController@create`           | `auth` | －                                     | F-05                         |
| POST     | `/tasks`                           | `tasks.store`                 | `TaskController@store`            | `auth` | －                                     | F-05                         |
| GET      | `/tasks/{task}/edit`               | `tasks.edit`                  | `TaskController@edit`             | `auth` | `TaskPolicy@update`                    | F-06・F-07                   |
| PUT      | `/tasks/{task}`                    | `tasks.update`                | `TaskController@update`           | `auth` | `TaskPolicy@update`                    | F-06                         |
| DELETE   | `/tasks/{task}`                    | `tasks.destroy`               | `TaskController@destroy`          | `auth` | `TaskPolicy@delete`                    | F-07                         |
| GET      | `/mail-recipients`                 | `mail-recipients.index`       | `MailRecipientController@index`   | `auth` | －                                     | F-15                         |
| POST     | `/mail-recipients`                 | `mail-recipients.store`       | `MailRecipientController@store`   | `auth` | －                                     | F-15                         |
| PUT      | `/mail-recipients/{mailRecipient}` | `mail-recipients.update`      | `MailRecipientController@update`  | `auth` | `MailRecipientPolicy@update`           | F-15                         |
| DELETE   | `/mail-recipients/{mailRecipient}` | `mail-recipients.destroy`     | `MailRecipientController@destroy` | `auth` | `MailRecipientPolicy@delete`           | F-15                         |
| GET      | `/assignments`                     | `assignments.index`           | `AssignmentController@index`      | `auth` | `ChildPolicy@view`（`?child=` の子供） | F-23                         |
| PUT      | `/children/{child}/assignments`    | `children.assignments.update` | `AssignmentController@update`     | `auth` | `ChildPolicy@update`                   | F-23                         |

- 子供・やることの `show`（1件を見るだけの画面）は作らない。画面一覧に無いため
- メール送信先は、1つの画面（SC-12）で登録・更新・削除をするので、`create`・`edit` の画面も作らない
- チェック画面での子供の切り替え（F-20）は、`/?child=3` のように、URI に子供の番号を付けて開き直す。番号が無いときと、その番号の子供が消されていたときは、1人目の子供を出す
- やることの割り当て画面のタブも、`/assignments?child=3` のように開き直す。番号が無いときと、その番号の子供が消されていたときは、1人目の子供を出す。そのため、保存していない変更は、タブを変えると消える（UC-23）
- やることを押したとき（F-04）は、1つのルートで、印を付ける・外すを切り替える（Q-06）
- 割り当ての保存（F-23）は、選んでいる子供の朝・夜の割り当てを、まとめて保存する。変わった所だけ足したり消したりする（`docs/crud-matrix.md`）
- 時刻が来たら表示を変える仕組み（Q-33）には、ルートを使わない。チェック画面の JavaScript が、次の境目の時刻（5:00・7:31・14:00・20:31）に画面を開き直す
- 開いている間に消されたデータの番号が URL に入っていると、Laravel の標準では 404 になる。そうならないよう、ルートに `missing()` を付けて、設計書で決めた画面に移す
  - 子供・やること・メール送信先の更新・削除：一覧に戻し、「この○○はすでに削除されています」を出す（Q-83）
  - 割り当ての保存で、子供が消されていたとき：やることの割り当て画面に戻し、「やることの割り当てを保存できませんでした。もう一度お試しください」を出す（Q-75）。やることが消されていたときは、URL に出てこないので、保存の処理の中で調べて、同じメッセージを出す
  - やることを押したときに、割り当てが消されていたとき：メッセージを出さずに、チェック画面を出し直す（例外一覧 No 5）
- メール送信（F-10）・ポイント累積（F-11）・ポイントリセット（F-12）は、タイマーが動かすコマンドなので、ルートは無い（`docs/architecture.md`）

## 認可

- 認可は、コントローラーの `$this->authorize()` で、Policy を使って行う（ミドルウェアでは行わない。CLAUDE.md の開発ルール）
- ほかの家族のデータのときは、Policy が断り、Laravel の標準の「403 Forbidden」の画面が出る（`docs/permission-matrix.md`）
- 登録（`store`）と一覧（`index`）は、いつも自分の家族のデータを使うので、認可は無い
