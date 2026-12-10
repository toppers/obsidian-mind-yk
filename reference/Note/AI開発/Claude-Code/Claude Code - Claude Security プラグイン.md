---
date: 2026-12-06
description: "Claude Security プラグイン — 複数のエージェントがコードベースの脆弱性を探し、検証し、修正のパッチファイルまで作る公式プラグイン。4 つの仕事、安全性、コスト、security-guidance との違い"
tags:
  - reference
  - claude-code
  - plugin
  - security
---

# Claude Security プラグイン

コードベースの脆弱性を、複数のエージェントが探して、検証し、修正案まで作る公式プラグイン。Anthropic のホスト型製品「Claude Security」の、Claude Code 内で動く版。呼び出したときだけ動く。常時動くフックの [[Claude Code - security-guidance プラグイン]] とは別物。

- 手元の状態（2026-12-06 時点）: `claude-security@claude-plugins-official`、0.13.1、user スコープ、有効。
- 実体: `~\.claude\plugins\cache\claude-plugins-official\claude-security\0.13.1\`（`README.md`、`.claude-plugin/plugin.json`、`skills/claude-security/SKILL.md`）。作者は Anthropic（`plugin.json` の記載）。
- 出典: 上記のファイル。実際にスキャンを走らせてはいない (unverified)。

## 何をするか

エージェントのチームが、セキュリティ研究者の役を担う。

1. コードの構造を地図にする。
2. すべてのコンポーネントで、悪用できる欠陥を探す。
3. 見つけた指摘を、独立した検証役の一団が、反証しようとして確かめる。確認できたものだけが、報告書に載る。

## 4 つの仕事（`/claude-security` のメニュー）

| 仕事 | 内容 |
|---|---|
| Scan codebase（推奨） | リポジトリ全体、または一部をスキャンする |
| Scan changes | このブランチ、PR、または 1 つのコミットの差分をスキャンする |
| Vulnerability Triage | 他のスキャナの結果（SARIF ファイル）や、以前の報告書を、コードと照らして仕分ける |
| Suggest patches | 指摘を、パッチファイルにする。各パッチは、エージェントの一団が分析する。適用は、利用者が選んだときだけ |

そのほか、次がある。

- `/claude-security:threat-model`: 脅威モデルの作成と更新
- 同梱のスキル: GitHub Action による PR レビュー（`ci-review`）、攻撃面の分析（`attack-surface-analysis`）、ホスト型の指摘の表示（`hosted`）

## 安全性（README の記載）

- **自動適用なし**: コミット、push、PR の作成はしない。修正案は、ディスク上のパッチファイル。
- **信頼するコード向け**: 自分のコードのスキャンが前提。信頼できないリポジトリは、セッション全体を隔離してからスキャンする。
- **権限**: 利用者のセッションの権限で動く。ファイルの読み取りと、プラグイン自身の質問だけが、事前に許可されている。
- **推奨モデル**: Claude Opus 5.5 または Fable 5.2。

## 注意点

- **コスト**: 多数のエージェントが動くので、トークンと時間を使う。スキャンの開始前に、確認の質問が出る。North Star の「トークン削減」と、天秤にかける対象。
- **`security-guidance` との違い**: こちらは、リポジトリ全体を、あとから体系的に調べる。[[Claude Code - security-guidance プラグイン]] は、編集のたびに、差分を見張る。
- **使いどころ（inferred）**: TECSCDE-DT-EL や gmailfilter のようなコードを書くリポジトリで、リリースの前などに、「Scan codebase」を 1 回走らせる使い方が向いていると考えられる。この vault は主に Markdown ノートなので、対象にならない。

## Related

- [[Claude Code - security-guidance プラグイン]] — 常時動くフック型の、生成コードの見張り
- [[Claude-Code-Plugins]] — プラグインと MCP の接続状況の整理メモ
