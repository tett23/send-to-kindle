# 仕様

## send-to-kindle

ファイルをKindleのメールアドレスへ添付して送るコマンド（[ADR 0002](adr/0002-port-send-to-kindle-to-rust.md)）。

### 使い方

```
send-to-kindle [--env-file <パス>] <ファイル>
send-to-kindle --help
```

- `--env-file <パス>`、`--env-file=<パス>`、`-e <パス>` で設定を読むファイルを指定する。オプションはファイルの前後どちらに置いてもよい。
- `-h` または `--help` が `--` より前にあれば、ほかの引数（不正なものを含む）にかかわらず、ヘルプを標準出力に表示して終了コード0で終わる。設定やファイルは読まない（[ADR 0005](adr/0005-cli-help.md)）。
  - ヘルプには、バージョン、使い方、引数、オプション、設定（読む順序と項目）、送信内容、例を載せる。
- `--` より後ろの引数と、`-` だけの引数はファイルとして扱う。
- ファイルがちょうど1つでなければ、使い方を表示してエラーにする。
- 知らないオプションや、値の無い `--env-file` はエラーにし、理由と使い方を表示する。

### 設定

| 項目 | 内容 |
|---|---|
| `EMAIL` | 送信元のメールアドレス（Kindleの承認済みアドレス） |
| `SEND_TO_KINDLE_EMAIL` | Kindleのメールアドレス |
| `SMTP_HOST` | SMTPサーバーのホスト |
| `SMTP_PORT` | SMTPサーバーのポート |
| `SMTP_USER_NAME` | SMTPの認証に使うユーザー名 |
| `SMTP_PASSWORD` | SMTPの認証に使うパスワード |

- 次の場所を、この優先順位で読む（[ADR 0008](adr/0008-read-user-config-by-default.md)）。
  1. `--env-file` で指定したファイル。ファイルが無ければ `指定した .env がありません: <パス>` でエラーにする。
  2. 環境変数（シェルで指定されたもの）
  3. カレントディレクトリの `.env`
  4. ユーザーの設定ファイル
     - 環境変数 `XDG_CONFIG_HOME` が絶対パスなら `$XDG_CONFIG_HOME/send-to-kindle/.env`、そうでなければ `$HOME/.config/send-to-kindle/.env`。
     - `XDG_CONFIG_HOME` が空または相対パスなら、設定されていないものとして扱う。`HOME` も設定されていなければ読まない。
     - macOSでも同じパスとする。
- カレントディレクトリの `.env` とユーザーの設定ファイルは、無ければ読まない。存在するが読めなければ `<パス> を読めません: <理由>` でエラーにする。
- 設定項目ごとに、優先順位の高い場所から順に探し、最初に見つかった値を使う。場所ごとに一部の項目だけを書いてよい。
- 空文字の値は、その場所に無いものとして扱い、次の場所を探す。
- どの場所にも無い項目は `次の設定がありません: <項目, ...>（読んだ場所: <場所, ...>）` の形で列挙する。読んだ場所は、優先順位の順に、実際に読んだファイルのパスと「環境変数」を並べる。
- `SMTP_PORT` は正の整数（先頭が0でない数字列）でなければ `SMTP_PORT は正の整数で指定してください: <値>` でエラーにする。65535より大きければ `SMTP_PORT は 65535 以下で指定してください: <値>` でエラーにする（[ADR 0003](adr/0003-validate-smtp-port-range.md)）。

### `.env` の書式

- 空行と、`#` で始まる行は無視する。`=` を含まない行も無視する。
- `KEY=VALUE` の形式とし、行頭の `export ` は無視する。キーと値の前後の空白は取り除く。
- 値がシングルクォートで囲まれていれば、中身をそのまま使う。
- 値がダブルクォートで囲まれていれば、`\n`、`\r`、`\t`、`\"`、`\\` をエスケープとして解釈する。
- クォートしない値では、空白に続く `#` 以降をコメントとして取り除く。
- 変数展開（`${VAR}`）と、複数行にわたる値には対応しない。
- 同じキーが複数あれば、後のものを使う。

### メール

- 送信元 `EMAIL`、送信先 `SEND_TO_KINDLE_EMAIL`、件名「変換」、本文「book」。件名が「変換」だと、Kindleは送ったファイルをKindleの形式に変換する。
- ファイルを1つ添付する。名前はパスのファイル名部分とする。相対パスはカレントディレクトリを基準に解決し、絶対パスはそのまま使う。
- 添付するパスが通常のファイルでなければ `ファイルがありません: <解決後のパス>` でエラーにする。
- 添付ファイルのContent-Typeは拡張子（大文字小文字を区別しない）から決める。それ以外は `application/octet-stream` とする。

  | 拡張子 | Content-Type |
  |---|---|
  | `epub` | `application/epub+zip` |
  | `pdf` | `application/pdf` |
  | `doc` | `application/msword` |
  | `docx` | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` |
  | `rtf` | `application/rtf` |
  | `txt` | `text/plain` |
  | `htm`、`html` | `text/html` |
  | `jpg`、`jpeg` | `image/jpeg` |
  | `gif` | `image/gif` |
  | `png` | `image/png` |
  | `bmp` | `image/bmp` |

### 送信

- ポート465では最初からTLSで接続し、それ以外ではサーバーが対応していればSTARTTLSでTLSに切りかえる。STARTTLSに対応していないサーバーには平文で送る。
- 認証には `SMTP_USER_NAME` と `SMTP_PASSWORD` を使う。
- 失敗したら `送信できませんでした: <理由>` でエラーにする。
- 成功したら標準出力に `送信しました: <ファイル名> → <送信先>` を表示する。

### エラー

- 標準エラー出力に `send-to-kindle: <メッセージ>` の形で表示し、終了コード1で終わる。

## 開発プロセス

### ADR

- 実装の前に `docs/adr/` にADRを作成し、人間のレビューを経てからコミットする。
- ファイル名は `0001-feature-details.md` の形式（4桁の連番＋kebab-case）とする。
- コミット済みのADRはステータスの行を除いて変更できない。仕様を変更する場合は新しいADRを作成する。
- この制約は次の三か所で強制する。検査は独立したリポジトリの [adr-guard](https://github.com/tett23/adr-guard) が担う（[ADR 0001](adr/0001-adr-immutability-hooks.md)、[0004](adr/0004-continuous-integration.md)、[0009](adr/0009-use-external-adr-guard.md)）。
  - gitのpre-commit hook（`.githooks/pre-commit`）。手元にインストールした `adr-guard pre-commit --allow-status --allow-links` を実行する。
  - Claude CodeのPreToolUse hook（`.claude/settings.json`）。手元にインストールした `adr-guard claude-hook --allow-status` を実行する（[ADR 0016](adr/0016-allow-status-in-claude-hook.md)）。
  - CI。adr-guard のcomposite actionで `adr-guard check-range` を実行する。範囲内のマージ以外の各コミットを、親コミットとの差分で検査する。
    範囲内で一度でもADRを書きかえたコミットがあれば、後のコミットで戻していても失敗する。
- コミット済みのADRのステータスの行の変更は、pre-commit hook、Claude Codeのhook、CIで許可する（`--allow-status`、[ADR 0014](adr/0014-update-adr-guard-to-v0.5.0.md)、[0016](adr/0016-allow-status-in-claude-hook.md)）。adr-guard v0.5.0 以降では、`--allow-status` を付けないとステータスの行も変更できない。
- 各ADRは、行頭が `Status:` のステータスの行をちょうど1つ持つ。無い、または2つ以上あれば、pre-commit hookとCI（`adr-guard check-status`）でエラーになる（[ADR 0015](adr/0015-update-adr-guard-to-v0.8.0.md)）。
- ステータスの行は `Status: <トークン>` の形で書く。トークンは `proposed`、`accepted`、`accepted-pending`、`rejected`、`discarded`、`deprecated`、または `superseded [<変更の JSON 配列>]` である。変更は `{"by":[<修正したADRのリポジトリのルートからのパス>],"part":<変更した部分の名前か null>}` の形で書く（[ADR 0021](adr/0021-update-adr-guard-to-v0.13.1.md)）。
- 新しいADRは、最初に `Status: proposed` でコミットする。採択は後のコミットで `accepted` にする（[ADR 0021](adr/0021-update-adr-guard-to-v0.13.1.md)）。
- pre-commit hookとCIは、ステータスの行の状態遷移を検査する。この検査は `--allow-status`、`ADR_GUARD_ALLOW`、`ADR-Guard-Allow` のトレーラーでは免除されない（[ADR 0021](adr/0021-update-adr-guard-to-v0.13.1.md)）。
- 採択されたが、まだ実装されていないADRのステータスは `accepted-pending` とする。`adr-guard unimplemented` で一覧できる（[ADR 0019](adr/0019-update-adr-guard-to-v0.8.3.md)、[0021](adr/0021-update-adr-guard-to-v0.13.1.md)）。
- 監査や計測の記録（`docs/audit/`、`docs/audits/`、`docs/benchmarks/`、`docs/benchmark/` 以下のファイル）も、コミット済みのものは変更・削除・移動できない。`--allow-status` と `--allow-links` は記録には効かない。記録を直す場合は新しい記録を作成する（[ADR 0015](adr/0015-update-adr-guard-to-v0.8.0.md)、[0017](adr/0017-update-adr-guard-to-v0.8.1.md)）。
- コミット済みのADRのリンクだけの変更は、pre-commit hookとCIで許可する（`--allow-links`、[ADR 0013](adr/0013-update-adr-guard-to-v0.4.0.md)、[0018](adr/0018-update-adr-guard-to-v0.8.2.md)）。ADRの参照に限らず、リンク（インライン・参照形式）を付ける・外す・リンク先を変える変更、画像のリンク先とリンクの参照定義の行（`[1]: URL`）の変更が通る。リンクのテキストの変更、画像の追加・削除、自動リンク（`<URL>`）と本文のURLの変更は通らない。
- 文書（`.md`）の中のADRの参照（`ADR 0001` の形）には、ADRのファイルへのリンクを付ける。リンクが無ければ、pre-commit hookとCIでエラーになる（[ADR 0013](adr/0013-update-adr-guard-to-v0.4.0.md)）。`adr-guard links --fix` で付けられる。
- ADRの参照の直前の語（空白1つ）は修飾子として扱われる。`/` を含む語はディレクトリ、`-` を含む語はモジュール（`docs/<モジュール>/adr/`）のADRを指し、参照先が無ければpre-commit hookとCIでエラーになる（[ADR 0020](adr/0020-update-adr-guard-to-v0.10.0.md)）。このリポジトリのADRは `docs/adr/` だけにあるため、ほかのリポジトリのADRを参照するときは、`tett23/adr-guard の [ADR 0019: …](https://github.com/…)` のようにリンクのテキストごと外部リンクにする。
- 同じディレクトリに同じ番号のADRが2つ以上あれば、CI（`adr-guard check-numbers`）でエラーになる（[ADR 0020](adr/0020-update-adr-guard-to-v0.10.0.md)）。`adr-guard renumber` で直し、その振りなおしのコミットだけ `--allow-renumber` で許可する。

### CI

- GitHub Actions（`.github/workflows/ci.yml`）で、`main` へのpushとプルリクエストのときに実行する（[ADR 0004](adr/0004-continuous-integration.md)）。
- `rust` ジョブ：`cargo fmt --check`、`cargo clippy --all-targets -- -D warnings`、`cargo test` を実行する。
- `adr` ジョブ：adr-guard のcomposite action（バージョンのタグで指定。現在は `v0.14.0`）で、コミット済みのADRと記録が変更されていないこと（`check-range --allow-status --allow-links`）、ADRの参照にリンクがあること（`links`）、各ADRにステータスの行がちょうど1つあること（`check-status`）、ADRの番号が重複していないこと（`check-numbers`）を検査する（[ADR 0009](adr/0009-use-external-adr-guard.md)、[0011](adr/0011-pin-adr-guard-action-by-version.md)、[0012](adr/0012-update-adr-guard-to-v0.3.0.md)、[0013](adr/0013-update-adr-guard-to-v0.4.0.md)、[0014](adr/0014-update-adr-guard-to-v0.5.0.md)、[0015](adr/0015-update-adr-guard-to-v0.8.0.md)、[0017](adr/0017-update-adr-guard-to-v0.8.1.md)、[0018](adr/0018-update-adr-guard-to-v0.8.2.md)、[0019](adr/0019-update-adr-guard-to-v0.8.3.md)、[0020](adr/0020-update-adr-guard-to-v0.10.0.md)、[0021](adr/0021-update-adr-guard-to-v0.13.1.md)、[ADR 0022](adr/0022-update-adr-guard-to-v0.14.0.md)）。範囲は次のとおり。
  - プルリクエスト：ベースブランチの先端からプルリクエストの先端まで
  - `main` へのpush：push前の先端からpush後の先端まで。push前の先端が無ければルートコミットから
  - コミットメッセージのトレーラーに `ADR-Guard-Allow: <理由>` があるコミットは、ADRの書きかえを意図したものとして許可する（[ADR 0012](adr/0012-update-adr-guard-to-v0.3.0.md)）。

### リリース

- `v` で始まるタグをpushすると、GitHub Actions（`.github/workflows/release.yml`）がリリースを作成する（[ADR 0006](adr/0006-release-binaries.md)）。
- 手順：`Cargo.toml` の `version` を更新してコミットし、`v<version>` のタグをpushする。
- タグが `v<Cargo.toml の version>` と一致しなければ失敗する。一致すれば `cargo test --locked` を実行してからビルドする。
- 成果物
  - 次のターゲットごとの `send-to-kindle-<タグ>-<ターゲット>.tar.gz`。中身はバイナリ、`LICENSE`、`README.md`、`.env.example`（[ADR 0007](adr/0007-include-env-example-in-release-archive.md)）。アーカイブを作ったあと、これらがそろっていることを確かめ、欠けていれば失敗する。
    - `aarch64-apple-darwin`
    - `x86_64-apple-darwin`
    - `x86_64-unknown-linux-gnu`
  - すべてのアーカイブのSHA-256をまとめた `SHA256SUMS`
- リリースのタイトルはタグ名、本文はGitHubの自動生成とする。
- `-` を含むタグ（例：`v0.3.0-rc`）はプレリリースとして作成する。`Cargo.toml` の `version` も同じ形（例：`0.3.0-rc`）にする（[ADR 0010](adr/0010-prerelease-tags.md)）。
- macOS向けのバイナリは、Apple Developer IDによる署名と公証を行わない。Apple Silicon向けにはリンカーによるアドホック署名だけが付く。検疫の外し方はREADMEに記載する。

### 依存の方針

- 小さく再実装が容易なライブラリには依存せず、必要な範囲だけを再実装する（[ADR 0002](adr/0002-port-send-to-kindle-to-rust.md)）。
- 次のすべてを満たすものを「小さく再実装が容易」とみなす。
  - 必要な範囲が数十〜百数十行程度で書ける。
  - 必要な仕様が小さく、変わりにくい。
  - 正しさに暗号やプロトコルなどの専門的な知識を要さない。
- 現在の依存は `lettre`（SMTP送信、MIME、TLS）だけである。引数の解釈、`.env` の解析、Content-Typeの判定は再実装している。

## 破棄したADR

なし

## 文書変更時の CI

ビルドやテストの入力に当たらない文書だけを変更したときは、CI でビルドとテストを省略する。文書、ADR、記録に必要な検査は実行する。コード、設定、ビルド・テストの入力を含む変更では、既存の検査を実行する。 [workflow](../.github/workflows/ci.yml)
