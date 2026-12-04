# POLICY(2Poem の方針 / Policy)

## 日本語
- **誤訳より未移植**: 型を追えない・Python と Rust で結果が変わりうる・実行時エラーになりうる本体は自動移植せず `TODO` のまま残す。
- **実行はしない**: 変換は `ast` による静的解析のみ。元のコードは実行しない。
- **新しい REST は作らない**(Connect のみ)。JSON の扱いは RS-JSON の方針に従う。C 製の SQLite には依存しない(ORM のスキーマは PostgreSQL 向け、問い合わせ移植は純 Rust の sqlx、接続先は環境変数 `DATABASE_URL`)。
- 未了は確認せず自動で進める。実機・実サーバーで確認してから「完了」と書く。秘密(トークン等)は書かない。PyPI は「信頼された発行者」方式でトークンを使わない。
- 現状・完成予定・課題は `README.md` / `CLAUDE.md` / `PORTING.md` の「現状・完成予定・課題」を正とする。

## English
- **Unported beats mistranslated**: bodies whose types cannot be tracked, whose results can differ between Python and Rust, or that could fail at runtime are left as `TODO`.
- **Never execute**: conversion is static analysis through `ast`; the source code is never run.
- **No new REST** (Connect only). JSON handling follows the RS-JSON policy. No dependency on C-based SQLite (ORM schemas target PostgreSQL; ported queries use pure-Rust sqlx with the connection string in env `DATABASE_URL`).
- Unfinished work continues without asking; "done" is written only after checking on real devices/servers; secrets (tokens etc.) are never written. PyPI uses trusted publishing, so no token is used.
- Status, plan and issues live in the "Status, plan and issues" sections of `README.md` / `CLAUDE.md` / `PORTING.md`.

## Versionless API の方針 / Versionless API policy (2026-11-25)
**日本語**: このリポジトリのAPIは **Versionless**(URL・パッケージ名に `v1` 等を付けず、互換性を壊さず足すだけで進化させる)。欄は足すだけ・足す欄は省略可能・知らない欄は無視・名前変更は新名を足して旧を非推奨に(期限は既定で6か月以上、使用0を確認してから削除)・enumは未知の値を許容・安全上の緊急修正は例外。既存の `.v1` は呼び出し側を壊さないよう当面残し、版なしの別名を追加して段階的に畳む。詳細・出典は [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md) 末尾。適用はこれから順に行う。
**English**: This repository's APIs are **Versionless**: no `v1` in URLs or package names; evolve by adding only, without breaking compatibility. Only add fields, new fields are optional, ignore unknown fields, rename by adding the new name and deprecating the old (default deadline 6 months or more, remove only after confirming zero use), tolerate unknown enum values, emergency security fixes are the exception. Existing `.v1` names stay for now so callers do not break; a versionless alias is added and `.v1` is retired in stages. Details and sources: the end of [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md). Rollout is step by step.

## API 方針: REST 全廃・gRPC / Connect へ
**日本語**: このリポジトリでは **REST API を新規に作らない**。ブラウザ・`curl` から呼ぶ API は **Connect の単純呼び出し**(`POST /<パッケージ>.<Service>/<Method>`、`content-type: application/json`)、サービス間は **gRPC / gRPC-web**。GraphQL は読み取り専用。既存の REST は触るときに移し、移したら旧経路は消す。JSON は RS-JSON(`from_str_secure` / `parse_secure`)で読む。例外は相手の規格が形を決めるもの(ACME、OAuth/OIDC のコールバック、第三者の Webhook、ヘルスチェック、静的ファイル、OTLP)のみ。迷ったら Connect。正本は [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md)。
**English**: This repository **does not add new REST APIs**. APIs called from browsers or `curl` use **Connect unary calls** (`POST /<package>.<Service>/<Method>`, `content-type: application/json`); service-to-service calls use **gRPC / gRPC-web**. GraphQL is read-only. Existing REST is migrated when touched and the old route is removed. Read JSON with RS-JSON (`from_str_secure` / `parse_secure`). Exceptions are only shapes dictated by someone else's standard (ACME, OAuth/OIDC callbacks, third-party webhooks, health checks, static files, OTLP). When in doubt, use Connect. Source of truth: the link above.

## 完成まで作り切る方針 / Finish everything policy (2026-11-27)
**日本語**: 全リポジトリで、**未確認は自動で確認し、未実施は実施し、未了は完成させる**(確認を求めず進める)。使用頻度が低いと判断される機能や、**1から作り直す大規模開発になる内容でも、やめずに最後まで開発・TEST・DEBUGする**(別の方式で済ませない、後回しにしない)。進め方: 調査(英語・日本語の検索とGitHub) → 設計 → 実装 → 実機/実データで確認 → 失敗は原因を直して再試験 → README・CLAUDE・PORTING・POLICY を日英で更新 → push。「できた」と書くのは実測した範囲だけ、確認できなかった所は「未確認」と正直に書く。例外(確認を取る): 元に戻せない削除、秘密の公開、所有者の認証・決済・実機操作が要るもの、利用者のシステム設定の変更。
**English**: In every repository, **verify what is unverified, do what is not yet done, and finish what is unfinished** automatically, without asking. Even features that look rarely used, or work that means **a large rewrite from scratch, are developed, tested and debugged to the end** (no substituting another approach, no postponing). Method: research (English and Japanese search plus GitHub) -> design -> implement -> verify on real devices or data -> fix causes and retest on failure -> update README, CLAUDE, PORTING and POLICY in Japanese and English -> push. Write "done" only for what was measured, and say "unverified" honestly for the rest. Exceptions that still need confirmation: irreversible deletions, publishing secrets, anything needing the owner's authentication, payment or real-device actions, and changes to the user's system settings.
## 2026-12-05 2Poem の出力を安全側に: 未移植は 501・ローカル待ち受け・本文の上限 / Safer 2Poem output: 501 when unported, local bind, body limit

**日本語**(`pl2pl web` の Python → Poem / RPoem 経路は 2Poem を使います)
- 不具合: 2Poem の出力は、移植できていないルートにも 200 の成功応答を返し、`0.0.0.0` で待ち受け、本文の上限がありませんでした。DB エラーの中身も応答に出ていました。
- 直した内容: 未移植のルート(画面の骨組みを含む)は 501、待ち受けは `127.0.0.1`、本文は 64KiB まで(超過 413)、`nosniff` を付け、DB エラーの詳細はサーバーのログだけに出します。
- 実測(WSL): 見本4つ × poem・rpoem の8通りがビルド・起動し、`127.0.0.1` で待ち受け。未移植の `/hello` は 501、大きい本文は一致するルートで 413。2Poem の試験は35件成功(Windows)。
- 注意: rpoem の出力では、存在しないパスやメソッドは上限の確認の前に 404 / 405 になります。DB を使う見本の実行は確認していません。

**English** (the Python to Poem / RPoem path of `pl2pl web` uses 2Poem)
- Bug: 2Poem outputs answered 200 success for unported routes, listened on `0.0.0.0`, had no body limit and put database error details into responses.
- Fix: unported routes (view skeletons included) answer 501, the server listens on `127.0.0.1`, bodies are limited to 64 KiB (413), `nosniff` is sent, and database error details go only to the server log.
- Verified (WSL): all eight combinations of the four examples with poem and rpoem build, start and listen on `127.0.0.1`. The unported `/hello` answers 501 and a large body gets 413 on a matching route. 35 2Poem tests pass (Windows).
- Note: in the rpoem output, unknown paths or methods answer 404 / 405 before the size check. Running the database examples was not checked.

**引っ越し可能な再開メッセージ / Portable resume message**
- 日本語: 前の続きです。`github.com/aon-co-jp/pl2pl`、`2Poem`、`runo` を clone し、`runo/PORTING.md` の末尾を読んでください。次は 2Poem と Java_to の CI の確認と、2FastAPI の出力の未移植の応答の確認。期限は 2026-12-05 12:55。pl2pl 関連最優先、実測してから完了(push 後は CI も確認)、秘密は書かない、新しい REST は作らない、日英で README・CLAUDE・PORTING・POLICY を読んで更新して commit・push・VPS 反映、返答は日本語のみ。php-cli・Sinatra・Mojolicious の導入、JDBC ドライバーの取得、RFastAPI の公開は許可があるまで行わない。
- English: Continuing. Clone `aon-co-jp/pl2pl`, `2Poem` and `runo` and read the end of `runo/PORTING.md`. Next: check the CI of 2Poem and Java_to, and how 2FastAPI outputs answer unported code. Deadline 2026-12-05 12:55. pl2pl first, verify before claiming done (check CI after pushing), no secrets, no new REST, update the four docs in Japanese and English, commit, push and update the VPS, reply in Japanese. Do not install php-cli, Sinatra or Mojolicious, download a JDBC driver, or publish RFastAPI until permitted.
