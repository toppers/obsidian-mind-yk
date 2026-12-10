---
date: 2026-12-06
description: "security-guidance — Anthropic 公式の Claude Code プラグイン。編集時のパターン警告、応答終了時の LLM 差分レビュー、コミット時のエージェントレビューの 3 層で、生成コードの脆弱性を見張る"
tags:
  - reference
  - claude-code
  - plugin
  - security
---

# security-guidance プラグイン

Claude が書いたコードのセキュリティを、自動で見張る公式プラグイン。**フック**として動く。スキルのように呼び出して使うものではない。作者は Anthropic（プラグイン `plugin.json` の記載）。

- 手元の状態（2026-12-06 時点）: `security-guidance@anthropic-plugin-directory`、2.0.23、user スコープ、有効。
- 実体: `~\.claude\plugins\marketplaces\claude-plugins-official\plugins\security-guidance\`（`README.md`、`.claude-plugin/plugin.json`、`hooks/`）。
- 出典: 上記の `README.md` と `plugin.json`。実際の検出の頻度は、未確認 (unverified)。

## 3 つの層

| 層 | いつ | 内容 | 認証情報 |
|---|---|---|---|
| 1. パターン警告 | `Edit` / `Write` の直後 | 危険なパターンを正規表現で検出し、注意を出す。約 37 種類。例: `yaml.load`、`pickle.load`、`torch.load(weights_only=False)`、生の `innerHTML`、ハードコードされた秘密情報 | 不要 |
| 2. LLM による差分レビュー | Claude が 1 回の応答を終えたとき（Stop） | 差分を最新の Opus へ送り、重大な指摘を Claude に戻す。あなたが見る前に、修正される | 必要 |
| 3. エージェントによるコミットレビュー | `git commit` | 関連ファイルを読み、データの流れをたどる。ファイルをまたぐ脆弱性（IDOR、認証の迂回、複数ファイルにまたがる SSRF）を探す | 必要 |

検出の対象は、インジェクション、XSS、SSRF、秘密情報のハードコード、IDOR、認証の迂回、安全でないデシリアライズ、パストラバーサルなど、25 種類以上。

## 注意点

- **コスト**: 層 2 と層 3 は LLM を呼ぶ。既定では最新の Opus を使うので、トークンを消費する。モデルは、環境変数 `SECURITY_REVIEW_MODEL`（差分レビュー）と `SG_AGENTIC_MODEL`（コミットレビュー）で変えられる。North Star の「トークン削減」と、天秤にかける対象。
- **初回の準備**: 最初のセッションで、Agent SDK を `pip` で `~/.claude/security/` に入れる。失敗すると、10 分後から再試行し、待ち時間は最大 4 時間まで延びる。
- **無効にする**: `claude plugin disable security-guidance`。
- **向き不向き**: この vault は主に Markdown ノートなので、効果は小さいと考えられる (inferred)。コードを書くリポジトリ（TECSCDE-DT-EL、gmailfilter など）では役に立つ。

## Related

- [[Claude Code - Claude Security プラグイン]] — 呼び出したときだけ動く、リポジトリ全体の脆弱性スキャンと修正案の作成
- [[Claude-Code-Plugins]] — プラグインと MCP の接続状況の整理メモ
- [[How Anthropic secures its AI-native software development lifecycle]] — Anthropic が、このプラグインを社内のセキュリティレビューに使っていると述べる記事（クリップ）
