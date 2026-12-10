---
date: 2026-05-16
description: "uvx の実行例（gcloud 認証後に google-agents-cli setup）と、uvx が選ぶ Python インタプリタ（uv 管理の 3.14.0、mise の 3.14.7 ではない）の確認結果（2026-12-06）"
tags:
  - reference
  - python
  - uv
---

gcloud auth application-default login

Bash($env:PYTHONUTF8=1; chcp 65001 | Out-Null; uvx google-agents-cli setup)

## uvx が呼び出す Python インタプリタ（2026-12-06 確認、uv 0.10.2）

`uvx` は、uv が管理する **Python 3.14.0** を使う。

```
C:\Users\ykomi\AppData\Roaming\uv\python\cpython-3.14-windows-x86_64-none\python.exe
```

- ツールは、uv のキャッシュ内の使い捨て仮想環境（`C:\Users\ykomi\AppData\Local\uv\cache\archive-v0\<ハッシュ>\Scripts\python.exe`）で動く。その元になる Python が、上の 3.14.0。`uvx --from pip python -c "import sys; print(sys.executable)"` で実測した。
- `uv python find` も同じ 3.14.0 を返す。PowerShell の cwd でも、vault の cwd でも変わらない。
- **mise の `3.14.7` が新しくても選ばれない**。uv は、既定（`python-preference`）で、自分が管理する Python を、システムや mise の Python より優先するため。
- `uvx` と `uv` は、`C:\Users\ykomi\.local\bin\` にある。`~\.direnv\bin\` にも同名があり、どちらが先に呼ばれるかは PATH の順。

### 変える方法

- 一度だけ: `uvx --python 3.13 <ツール>`
- 常に: `uv python pin --global 3.13`、または環境変数 `UV_PYTHON`
- 管理分を避ける: `--python-preference only-system`。ただし、手元では、レジストリに登録された `pythoncore-3.13-64` が存在せず、エラーになった。使うなら、このパスの確認が先。

### 未確認 (unverified)

ホームの `~\.python-version`（中身は `3.13.11`）が、`uvx` に効くかは未確認。実測は `/tmp` から行った。効く場合は、3.13.11 が選ばれる。

## Related

- [[uv-tool]] — `uv tool` でインストール済みの CLI 一覧
- [[uv-使い方]] — ローカルパッケージを依存に加える方法
