# send-to-kindle

[![CI](https://github.com/tett23/send-to-kindle/actions/workflows/ci.yml/badge.svg)](https://github.com/tett23/send-to-kindle/actions/workflows/ci.yml)

ファイルをKindleのメールアドレスへ添付して送るコマンド。

## インストール

### リリースから

[Releases](https://github.com/tett23/send-to-kindle/releases) に、環境ごとのアーカイブと、チェックサムをまとめた `SHA256SUMS` を置いている。

| 環境 | ターゲット |
|---|---|
| macOS（Apple Silicon） | `aarch64-apple-darwin` |
| macOS（Intel） | `x86_64-apple-darwin` |
| Linux（x86_64） | `x86_64-unknown-linux-gnu` |

アーカイブ名は `send-to-kindle-<タグ>-<ターゲット>.tar.gz` である。
ダウンロードには `curl`、`gh`、ブラウザのどれを使ってもよい。
macOSでは、`curl` か `gh` を使うと検疫の対処が要らない（後述）。

#### `curl` でダウンロードする

```sh
tag=v0.3.1
target=aarch64-apple-darwin
archive="send-to-kindle-$tag-$target.tar.gz"
curl -fsSLO "https://github.com/tett23/send-to-kindle/releases/download/$tag/$archive"
curl -fsSLO "https://github.com/tett23/send-to-kindle/releases/download/$tag/SHA256SUMS"
```

#### `gh` でダウンロードする

```sh
tag=v0.3.1
target=aarch64-apple-darwin
archive="send-to-kindle-$tag-$target.tar.gz"
gh release download "$tag" --repo tett23/send-to-kindle --pattern "$archive" --pattern SHA256SUMS
```

#### 展開して配置する

チェックサムを確かめてから展開し、`PATH` の通ったディレクトリに置く。
アーカイブには設定の例 `.env.example` も入っているので、設定ファイルの置き場所へコピーして値を書きかえる（v0.1.0 のアーカイブには入っていない）。

```sh
grep "$archive" SHA256SUMS | shasum -a 256 -c   # Linuxでは sha256sum -c
tar -xzf "$archive"
mv "${archive%.tar.gz}/send-to-kindle" ~/.local/bin/
mkdir -p ~/.config/send-to-kindle
cp "${archive%.tar.gz}/.env.example" ~/.config/send-to-kindle/.env
```

#### 署名と検疫（macOS）

macOS向けのバイナリは、Apple Developer IDによる署名と公証（notarization）をしていない。
Apple Silicon向けのバイナリには、ビルド時に付くアドホック署名だけが付いている。

ブラウザでダウンロードしたファイルには検疫属性（`com.apple.quarantine`）が付き、そのまま実行するとGatekeeperに止められる。
展開したバイナリにも検疫属性は引き継がれる。
一方、`curl` や `gh` でダウンロードしたファイルには検疫属性が付かないため、そのまま実行できる。

ブラウザでダウンロードした場合は、検疫を外す必要がある。
検疫を外すと、そのバイナリを信頼して実行することになる。
上のとおりチェックサムを確かめてから、次のコマンドで外す。

```sh
xattr -d com.apple.quarantine ~/.local/bin/send-to-kindle
```

検疫属性が付いているかは `xattr -p com.apple.quarantine <パス>` で確かめられる。
付いていなければ `No such xattr` と表示されるだけで、外す必要はない。

### ソースから

Rustのツールチェインが必要。

```sh
cargo install --path .
```

## 使い方

```sh
send-to-kindle [--env-file <パス>] <ファイル>
```

設定は次の場所から読む。上ほど優先し、項目ごとに最初に見つかった値を使う。

1. `--env-file`（短縮形 `-e`）で指定したファイル
2. 環境変数
3. カレントディレクトリの `.env`
4. ユーザーの設定ファイル `~/.config/send-to-kindle/.env`（`XDG_CONFIG_HOME` を設定していれば `$XDG_CONFIG_HOME/send-to-kindle/.env`）

ふだんはユーザーの設定ファイルにすべての項目を書いておけば、オプションなしで使える。
設定の例は [.env.example](.env.example) にある（リリースのアーカイブにも入っている）。コピーして値を書きかえる。

```sh
mkdir -p ~/.config/send-to-kindle
cp .env.example ~/.config/send-to-kindle/.env
send-to-kindle book.epub
```

一部の項目だけを環境変数やカレントディレクトリの `.env` で上書きすることもできる。

```sh
SEND_TO_KINDLE_EMAIL=other@kindle.com send-to-kindle book.epub
```

`EMAIL` は、gitなどほかのツールのためにシェルで設定されていることがある。
その場合はユーザーの設定ファイルの値より優先されるので、`unset EMAIL` するか、`--env-file` で設定ファイルを指定する。

オプションや設定の一覧は `send-to-kindle --help` で表示できる。
件名「変換」で送るため、KindleはファイルをKindleの形式に変換する。
詳しい挙動は [docs/specifications.md](docs/specifications.md) を参照。

### GmailのSMTPを使う

Gmailから送る場合は、Googleアカウントのパスワードではなく「アプリ パスワード」を使う。

1. Googleアカウントで2段階認証プロセスを有効にする。アプリ パスワードは、2段階認証プロセスを有効にしたアカウントでしか作れない。
2. [アプリ パスワード](https://myaccount.google.com/apppasswords)のページを開き、アプリ名（例：`send-to-kindle`）を入力して作成する。
3. 表示された16文字のパスワードを `SMTP_PASSWORD` に設定する。パスワードは作成時にしか表示されないので、すぐに控える。表示に含まれる空白は取り除く。

詳しくはGoogleのヘルプ「[アプリ パスワードでログインする](https://support.google.com/accounts/answer/185833)」を参照。
職場や学校のアカウント（Google Workspace）では、管理者がアプリ パスワードを無効にしていると作成できない。

設定は次のようにする。

```sh
EMAIL=you@gmail.com
SEND_TO_KINDLE_EMAIL=you@kindle.com
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER_NAME=you@gmail.com
SMTP_PASSWORD=abcdefghijklmnop
```

`EMAIL` のGmailアドレスは、Amazonの「コンテンツと端末の管理」→「設定」→「パーソナル・ドキュメント設定」で、承認済みEメールアドレスに追加しておく。

## 開発

[adr-guard](https://github.com/tett23/adr-guard) をインストールし、クローン後にgitのhookを有効化する。
adr-guard のインストール方法は、adr-guard のREADMEを参照。

```sh
cargo install --git https://github.com/tett23/adr-guard --tag v0.14.0
git config core.hooksPath .githooks
```

テストは `cargo test` で実行する。

設計判断は `docs/adr/` にADRとして記録する。
コミット済みのADRはステータスの行を除いて変更できず、adr-guard によって、pre-commit hook、Claude Codeのhook、CIで強制される。
ステータスの行の変更は、pre-commit hookとCIの `--allow-status`（Claude Codeのhookは `adr-guard claude-hook --allow-status`）で許可される。
各ADRには、行頭が `Status:` のステータスの行をちょうど1つ書く。無い、または2つ以上あると、pre-commit hookとCIでエラーになる。`adr-guard check-status` で確かめられる。
ステータスの行は `Status: <トークン>` の形で書く。トークンは `proposed`、`accepted`、`accepted-pending`、`rejected`、`discarded`、`deprecated`、または `superseded [<変更の JSON 配列>]` である。修正されたADRは `superseded [{"by":["docs/adr/<修正したADR>"],"part":"<変更した部分>"}]` とする。
新しいADRは、最初に `Status: proposed` でコミットする。採択は後のコミットで `accepted` にする。
採択されたが、まだ実装されていないADRのステータスは `accepted-pending` とする。`adr-guard unimplemented` で一覧できる。
pre-commit hookとCIは、ステータスの行の状態遷移（`proposed` から `accepted` へ、など）を検査する。この検査は `--allow-status`、`ADR_GUARD_ALLOW`、`ADR-Guard-Allow` のトレーラーでは免除されない。
監査や計測の記録（`docs/audit/`、`docs/audits/`、`docs/benchmarks/`、`docs/benchmark/` 以下のファイル）も、コミット済みのものは変更・削除・移動できない。`--allow-status` と `--allow-links` は記録には効かないため、直す場合は新しい記録を作成する。
adr-guard が手元に無いと、pre-commit hookはコミットを拒否し、Claude Codeのhookは編集を止めない。

文書（`.md`）の中のADRの参照（`ADR 0001` の形）には、ADRのファイルへのリンクが要る。リンクが無いと、pre-commit hookとCIでエラーになる。
`adr-guard links --fix` でリンクを付けられる。コミット済みのADRは `adr-guard links --fix --include-committed` で直す。
参照の直前の語（空白1つ）は修飾子として扱われ、`/` か `-` を含む語のときは、その語が指すディレクトリやモジュールのADRへのリンクが要る。ほかのリポジトリのADRは、`tett23/adr-guard の [ADR 0019: …](https://github.com/…)` のようにリンクのテキストごと外部リンクにする。
同じディレクトリに同じ番号のADRが2つ以上あると、CIでエラーになる。`adr-guard check-numbers` で確かめ、`adr-guard renumber` で直す。振りなおしのコミットには `--allow-renumber` が要る。
コミット済みのADRのリンクだけの変更（リンクを付ける・外す・リンク先を変える）は、pre-commit hookとCIの `--allow-links` で許可される。リンクのテキストや本文は変更できない。

それ以外の書きかえ（書式の修正など）を意図して行うのは緊急時に限る。その場合は、書きかえをほかの変更と分けて1つのコミットにし、環境変数 `ADR_GUARD_ALLOW` に理由を入れてコミットする。
コミットメッセージの最後の段落には `ADR-Guard-Allow: <理由>` のトレーラーを付け、CIの検査を通す。
詳しくは adr-guard のREADMEの「[意図してADRを書きかえる場合](https://github.com/tett23/adr-guard#意図してadrを書きかえる場合)」を参照。

### リリース

`Cargo.toml` の `version` を更新してコミットし、`v<version>` のタグをpushする。
GitHub Actionsがバイナリをビルドし、リリースを作成する。

```sh
git tag v0.1.0
git push origin v0.1.0
```

`-` を含むタグ（例：`v0.3.0-rc`）はプレリリースになる。このときは `Cargo.toml` の `version` も `0.3.0-rc` にする。

## License

[MIT](LICENSE)

## 文書変更時の CI

ビルドやテストの入力に当たらない文書だけを変更したときは、CI でビルドとテストを省略する。文書、ADR、記録に必要な検査は実行する。コード、設定、ビルド・テストの入力を含む変更では、既存の検査を実行する。 [workflow](.github/workflows/ci.yml)
