# Microsoft Build 2026 向け GitHub 関連アップデートのサマリー（草案）

2026-06-28 時点で、この環境から Microsoft Build 2026 の公式イベントページやブログ記事を直接確認できなかったため、本稿は GitHub の公式ドキュメントをもとに、Microsoft Build の文脈で取り上げやすい GitHub 関連の主要トピックを整理したものです。

## 1. GitHub Copilot: AI を使ったコーディング支援

GitHub Copilot は、開発者がコードを書きながら提案を受けたり、チャットで質問したり、CLI や GitHub 上でも利用できる AI コーディングアシスタントです。

- 主要な用途
  - IDE でのインライン提案
  - コードに関するチャット支援
  - コマンドラインや GitHub CLI からの支援
  - Pull Request での変更要約
  - 次の編集箇所を予測する補完機能
- 重要ポイント
  - 開発者の生産性向上とソフトウェア開発の高速化を狙う製品であること
  - GitHub のサイト・モバイル・Windows Terminal など複数環境で利用できること

出典
- GitHub Docs: https://docs.github.com/en/copilot/get-started/what-is-github-copilot
- GitHub Docs: https://docs.github.com/en/copilot/get-started/features

## 2. GitHub Models: AI モデルの開発・評価・実験

GitHub Models は、AI モデルを試したり、比較したり、評価したり、アプリケーション開発に活用したりするための開発者向け機能です。

- 主要な用途
  - モデルの探索と試験
  - モデルの比較・評価
  - プロンプト管理
  - AI アプリケーション開発の試作・改善
- 重要ポイント
  - AI のアイデアを実装に落とし込むための一連の開発体験を提供すること
  - 企業利用を前提にしたスケール対応の説明も含まれること

出典
- GitHub Docs: https://docs.github.com/en/github-models

## 3. GitHub Actions: CI/CD と自動化

GitHub Actions は、リポジトリ内でワークフローを自動化し、CI/CD やテスト、デプロイの実行を管理するための機能です。

- 主要な用途
  - リポジトリイベントに応じた自動化
  - GitHub-hosted runner を利用したジョブ実行
  - YAML によるカスタマイズ可能なワークフロー定義
  - ビルド成果物の attestations による追跡
- 重要ポイント
  - 開発者体験を改善しつつ、ソフトウェア提供パイプラインを自動化しやすい構成であること

出典
- GitHub Docs: https://docs.github.com/en/actions

## 4. セキュリティ・品質管理: GitHub の統合機能

GitHub では、コードの品質やセキュリティを開発フローに組み込みやすい機能が提供されています。

- 主要な用途
  - Code scanning による脆弱性・エラーの検出
  - Secret scanning による秘密情報の漏えい検知
  - Dependabot による依存関係の脆弱性管理
  - GitHub Advanced Security を用いたセキュリティ運用
- 重要ポイント
  - 開発とセキュリティを同じワークフロー内で扱える構成であること

出典
- GitHub Docs: https://docs.github.com/en/code-security

## 5. Microsoft Build での見どころ

Microsoft Build では、AI を活用した開発体験と、クラウド・開発基盤との統合が重要なトピックになりやすいです。GitHub そのものを中心に見ると、以下のテーマが特に関連性が高いと考えられます。

- AI を使ったプログラミング支援の実装
- 開発ワークフローの自動化と運用の効率化
- コード品質・セキュリティの運用強化
- 開発者が複数の開発環境で同じ体験を得られるようにする取り組み

## 6. 画像・スクリーンショット

本稿では、Microsoft Build 2026 の公式イベントページや GitHub の公式ブログ記事に直接アクセスできなかったため、追加のスクリーンショットは貼っていません。必要に応じて、後続で公式のイベントページやデモ動画の共有リンクを追記する形にできます。

## 7. 参考 URL

- GitHub Copilot documentation: https://docs.github.com/en/copilot
- GitHub Models: https://docs.github.com/en/github-models
- GitHub Actions documentation: https://docs.github.com/en/actions
- Security and code quality documentation: https://docs.github.com/en/code-security
