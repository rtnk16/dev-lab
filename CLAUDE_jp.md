# リポジトリの指示

[English](CLAUDE.md)

学習、実験、開発のための個人用ワークスペースです。固定のルールはここに書いたものだけで、それ以外は各自の判断に任せます。正は英語版で、`CLAUDE_jp.md`は読むための訳です。

## ドキュメント

- 作成するドキュメントは英語で書き、日本語訳を横に置きます（`README.md` → `README_jp.md`）。両者を相互にリンクし、同じコミットで両方を更新します。
- 訳すのは説明文だけで、コード、コマンド、パス、識別子は変えません。日本語では、日本語の文字と隣り合う半角文字の間にスペースを入れません（`Claude Codeの設定`）。
- 図はMarkdownの中に書きます（Mermaid、ASCIIツリー）。学習ノートとアプリのREADMEからは、同じ言語のルートREADMEへリンクします。
- 学習ノートには[`learning-note`スキル](.claude/skills/learning-note/SKILL_jp.md)を使います。

## アプリ

- 各アプリには、セットアップ、起動、テストの方法を説明する`README.md`と`README_jp.md`を置き、ルートのREADMEからリンクします。コードに合わせて最新に保ちます。

## 配置

- 学習ノートは`learning/<topic>/`、アプリは`projects/<name>/`に置きます。新しいファイルとディレクトリは`snake_case`、スキルのディレクトリは`kebab-case`にします。

## 検証

- ドキュメントを変更したら`python3 scripts/check_docs.py`を実行します。`Stop` hookとCIでも実行されます。コードはそのプロジェクトのテストを実行します。結果はそのまま報告します。

## Git

- 編集の前に`origin/main`と同期します。完了した変更ごとに英語のメッセージでコミットし、作業ブランチへpushします。ホストが許す場合はdraft pull requestを作成または更新します。
- 明示的な指示がない限り、`main`へのpush、force-push、マージ、リリース、デプロイは行いません。
- 秘密情報とローカル専用ファイル（`.claude/settings.local.json`、`CLAUDE.local.md`）はコミットしません。
- `codex`ブランチは、以前のCodexとCopilotの構成を残したアーカイブです。変更しません。
