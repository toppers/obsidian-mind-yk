---
date: 2026-12-09
description: "Claude Skills Manager（claude-skill-deployer）— スキルを Claude Code・Cursor・Kiro・Copilot に同期し、コスト計測・コーチングまで行う VS Code 拡張の機能と使い方。READMEの冒頭のみ読んだ要約（未検証）"
tags:
  - reference
  - tool
  - agent-skill
  - vscode
---

# Claude Skills Manager（claude-skill-deployer）

AI エージェント向けの「スキル」を管理する VS Code 拡張機能。Cursor と Kiro にも対応する。拡張機能 ID は `SerhiiVoinolovych.claude-skill-deployer`。

**信頼度**: AI が README の冒頭と `extension/README.md` の一部を読んで要約した内容（2026-12-09）。**コマンドは実行しておらず、Python 側の役割と `extension/src` の実装も未読（unverified）**。

## 主な機能（6 つ）

1. **スタック検出とスキル提案**: Terraform、Azure、Node、Python、CI/CD などの構成を検出し、合うスキルを提案する。
2. **スキルの一括デプロイ**: `.claude/skills/` を唯一の元データとして、Claude Code、Cursor、Kiro、GitHub Copilot に同期する。出力先は `.cursor/skills/`、`.kiro/skills/`、`.github/instructions/`。ブランチごとのスキル構成を保存し、チェックアウト時に復元する。
3. **コスト計測**: セッション、エージェント、モデルごとに支出を集計する。フックが有効なら、スキル呼び出し単位でも集計する。
4. **エージェント評価**: Agent Performance Index（0〜100）で、予測精度、帰属品質、学習率、タスク完了度を評価する。
5. **適応学習**: 実際に使われたスキルを観測して提案の精度を上げる。設定変更は Adaptation Log に前後のスナップショット付きで残る。
6. **コーチング**: HACE Coaching Engine が弱い指標を優先順位つきの助言にする。Session Coach が Claude のコンテキストへヒントを差し込む（1 セッション最大 3 件）。

Claude Code CLI は必須ではない。Cursor や Kiro だけでも動くが、セッショントランスクリプトや各種フックなどの全機能は Claude Code 利用時に使える。

## 構成（README の記載）

- 本体は `extension/`（TypeScript、ベンチマーク用スクリプトを含む）。
- ルートの Python ファイル（`cost_intelligence.py`、`agent_billing.py` など）はコスト関連（ファイル名からの推測、TBC）。
- `.github/workflows/` に CI と、Open VSX・Marketplace への公開ワークフローがある。

## 使い方（README の整理）

**VS Code / Cursor / Kiro**

1. インストール: VS Code は Visual Studio Marketplace、Cursor と Kiro は Open VSX。
2. 対象のワークスペースフォルダを開く。
3. アクティビティバーの Claude Skills で `Install Skill Library to ~/.claude/skills` を実行する（初回のみ。有効な全エージェントへ展開）。
4. `Install Relevant Skills for Workspace` を実行する（検出したスキルを各エージェントのパスへコピー）。
5. コマンドパレットの `Claude Skills: Show Cost Intelligence Dashboard` で、コスト・帰属・予測・ROI・改善アクションを見る。迷ったら `Claude Skills: Open Setup Wizard`。

**主なコマンド**

| コマンド | 用途 |
|---|---|
| Show Skill Usage Report | エージェント別の支出、スキル使用状況、提案 |
| Toggle MCP Force | 標準のファイル操作ツールを MCP 経由に強制 |
| Manage MCP Servers / Manage Efficiency Guards | MCP サーバやガードの切り替え |
| Export Skill Telemetry (CSV) | 監査用に CSV 出力 |
| Reset Mis-attributed Cost Data / Repair Claude Skills Data | データの修復・再集計 |

**CLI（VS Code なし）**

```text
py generate_skills.py sync-library          # ライブラリをグローバルに導入
py generate_skills.py generate --target .   # ワークスペースに関連スキルを導入
py generate_skills.py list --target .       # 検出されたスキル一覧
py generate_skills.py cost-report --target .
py generate_skills.py hooks install --target . --full   # コスト制御フック5種
py generate_skills.py sync --target .       # 一括同期
```

詳細は `extension/README.md`。

## 未確認・注意

- `generate_skills.py` は README が参照しているが、ルートのファイル一覧では確認できなかった。CLI を使う前に所在を確認する。
- このボールトの履歴には、同拡張のテレメトリ用フックが `.github/hooks/` に入っていた記録がある（[[Gotchas - Tooling & Config]]）。このリポジトリで過去に使っていたか、現在も使っているかは未確認。

## Related

- [[Agent-Skill-index]] — Agent-Skill 配下のノート索引
- [[AGENT-skill-設定方法]] — エージェント別のスキル設定ファイルパス一覧
- [[Gotchas - Tooling & Config]] — `.github/` の分類での言及
