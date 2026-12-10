---
date: 2026-12-08
description: "fdl.ps1 のヘルプ方式（コメントベースヘルプ・-h/-help・早期 exit 0）を他の PowerShell スクリプトにも付けさせるための、AIへの指示の書き方。AIの回答の要約（未検証）"
tags:
  - reference
  - powershell
  - prompt
---

# PowerShellスクリプトにヘルプを付けるAIへの指示（fdl.ps1方式）

2026-12-08、AIに「`fdl.ps1` のヘルプメッセージを他の PowerShell スクリプトでも作らせるには、どう指示するか」を尋ねた回答の記録。AI が読んだのは `fdl.ps1` の 1〜100 行目。**`fdl.ps1` 本体との照合と、指示文を実際に使った動作確認は未実施（unverified）**。

## 1. そのまま使える指示（汎用）

```text
<対象スクリプト.ps1> に、fdl.ps1 と同じ方式でヘルプ機能を実装してください。
要件:
1. スクリプト先頭にコメントベースヘルプ（<# ... #>）を記載する
   - .SYNOPSIS / .DESCRIPTION / 各パラメータの .PARAMETER / 具体的な .EXAMPLE（help・-h の例を含む）
2. [CmdletBinding()] を付与し、Get-Help および -? で表示できるようにする
3. [Alias('h')][switch]$help を追加し、-h / -help / サブコマンド help のいずれかが指定された場合は、
   環境変数チェックや本処理の前に `Get-Help -Name $PSCommandPath -Detailed` を実行して `exit 0` で終了する
```

補足: 位置引数やサブコマンドを持たない単純なスクリプトでは、「サブコマンド `help` も対応する」か「`-h` / `-help` / `-?` のみ」かを一言添える。余計な引数処理が増えない。

## 2. dotfiles の `win/` 配下での短い指示

`~/dotfiles/win/AGENTS.md` に同じルール（`fdl.ps1` 方式）が書かれている、という回答だった（TBC、AGENTS.md は未確認）。

```text
<対象スクリプト.ps1> に win/AGENTS.md の PowerShell スクリプト作成ルール（fdl.ps1 方式）に従ってヘルプを追加して
```

## 3. 指示に含めるとブレにくい 3 点

1. **セクション指定**: `.SYNOPSIS` / `.DESCRIPTION` / `.PARAMETER` / `.EXAMPLE`。特に既定値とエイリアスを `.PARAMETER` に書かせる。
2. **早期終了の位置**: 環境変数・ファイル存在・必須のチェックより**前**に `Get-Help -Name $PSCommandPath -Detailed; exit 0` を置く。後ろに置くと、ヘルプ表示の前にエラーで止まる。
3. **`Mandatory = $true` がある場合**: `-h` だけ渡しても必須パラメータの入力プロンプトが出るので、ヘルプ用の `ParameterSetName` を分けるか、必須チェックをヘルプ分岐の後に自前で行う。

## Related

- [[work/active/ps1|ps1]] — dotfiles の PowerShell スクリプト一覧
- [[programming-memo]] — 同じフォルダの PowerShell 断片メモ
