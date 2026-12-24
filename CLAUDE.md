# CLAUDE.md

**チャットでの返答も、作成する資料（設計書・PR 本文・イシューなど）も、日本語で書くこと。**

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## このリポジトリは何か

Petatto（ぺたっと）は、子供の「毎日のやること」チェックアプリ（Laravel 10・PHP 8.5・MySQL 8.4）。Blade の Web 画面を持つ。
決めごとは `docs/` にあり、コードより設計書が正。
実装と設計書が食い違ったら、コードではなく設計書を先に直す（ただし `docs/request.md` は直さない）。
設計書は、最後まで実物（実装）と一致させる。実装を変えたら、同じ作業の中で該当する設計書も直す。

## コマンド

Sail（Docker）上で動かす。`mysql`・phpMyAdmin（`http://localhost:8080`）も一緒に起動する。

```bash
./vendor/bin/sail up -d                  # 起動（アプリは http://localhost）
vendor/bin/pint --dirty                  # コミット前に、変更したファイルだけ整形
```

pint は `--dirty` を付けて実行する（付けないと、触っていないファイルまで整形されるため）。

`.env` は読まない（`.claude/settings.json` で拒否している。`.env.local`・`.env.production`・`.env.testing` なども同じ）。設定値を確認したいときは `.env.example` を見る。

## 設計書（`docs/`）

実装の前に、該当する機能（F-xx）と、下の表の設計書を読むこと。

**`docs/request.md` は変更禁止。** 元の要件そのもので、他の設計書はここから起こしている。要件と食い違う点は `docs/questions.md` に確認事項として挙げる。

### 決めごとの在りか

| 決めごと                             | 在りか                                                                                    |
| ------------------------------------ | ----------------------------------------------------------------------------------------- |
| 元の要件（依頼文）                   | `docs/request.md`                                                                         |
| 作る機能と、作らないもの、実装の順序 | `docs/feature-list.md`                                                                    |
| だれが何をするか（ユースケース）     | `docs/use-cases.md`                                                                       |
| 未確定の点と、置いている想定         | `docs/questions.md`                                                                       |
| 画面の一覧・項目・遷移               | `docs/screen-list.md`、`docs/screen-items.md`、`docs/screen-transitions.md`               |
| エンティティと関係                   | `docs/concept.md`                                                                         |
| テーブル・つながり・機能ごとの操作   | `docs/table-definitions.md`、`docs/er-diagram.md`、`docs/crud-matrix.md`                  |
| クラスと、できること                 | `docs/class-diagram.md`                                                                   |
| アプリの層の構造                     | `docs/architecture.md`                                                                    |
| URI・ルート名・コントローラー        | `docs/routing.md`                                                                         |
| 誰が何をできるか                     | `docs/permission-matrix.md`                                                               |
| 入力チェックとメッセージ             | `docs/screen-input-checks.md`、`docs/messages.md`、`docs/validation-rules.md`             |
| 例外の扱い                           | `docs/error-handling.md`                                                                  |
| 処理の流れ・状態遷移                 | `docs/sequence-diagrams.md`、`docs/state-transitions.md`                                  |
| テスト                               | `docs/test-viewpoints.md`（網羅）、`docs/acceptance-criteria.md`（手で試す分）            |
| テストケース                         | `docs/test-cases.md`                                                                      |
| コマンド・環境                       | `composer.json`、`package.json`、`compose.yaml`、`phpunit.xml`、`pint.json`               |

設計書どうしは ID でつながっている：`SC-01`（画面一覧）、`F-01`（機能）、`UC-01`（ユースケース）、`Q-01`（確認事項）、`TP-04-1`（テスト観点）、`TC-01`（テストケース）。

**`docs/questions.md` の Q-xx は、回答待ちの想定を含む。** 状態欄が空のものは未確定で、設計はその想定で進めている。回答が想定と違ったら、その Q-xx を参照している設計書（テスト観点を含む）も直す。

## アーキテクチャ

`routes/web.php` → `app/Http/Controllers/` → Blade。

流れは ルート → コントローラー → FormRequest・Policy → モデル → ビュー。

ログイン・ログアウト・ユーザー登録・パスワード再設定は Laravel Fortify で作る。ルートとコントローラーは Fortify が用意し、処理は `app/Actions/Fortify/` の Action に書く。層の図は `docs/architecture.md`。

## 開発ルール

- バリデーションは必ず FormRequest に分ける（Fortify の画面だけは例外で、`app/Actions/Fortify/` の Action の中に書く）
- 認可は必ず Policy に書き、コントローラーの `$this->authorize()` で適用する（ミドルウェアでは行わない）
- コントローラーは受付と返却に専念し、複雑な処理はモデルかサービスクラスへ
- コントローラー・モデル・FormRequest・Policy のメソッドには、引数と戻り値の型を書く。リレーションは `HasMany` などの具体的な型にする
- 主要なメソッドには PHPDoc を書く
- DB 操作は Eloquent で行う（クエリビルダや生 SQL は原則使わない）。N+1 は `with()` で防ぐ
- `foreach` より `map`・`filter` などの Collection メソッドを使う
- 機能ごとにブランチを切って main にマージする。コミットメッセージは `feat: やること登録を実装` の形（日本語）

## プルリクエスト

`create-pr` skill の手順で出す。
