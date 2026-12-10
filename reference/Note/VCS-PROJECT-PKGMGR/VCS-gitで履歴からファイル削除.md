---
date: 2026-03-29
description: "git filter-repo で履歴から特定ファイル（config/settings2.json）を削除し force push する手順。対象は bmx リポジトリ"
tags:
  - reference
  - git
---

```
remote.origin.url=git@github.com:ykominami/bmx.git

git filter-repo --path config/settings2.json --invert-paths

git push --force --all
git push --force --tags
```

## 一般的な手順（2026-12-02 追記）

上の3行は bmx の例（`config/settings2.json` の除去）。別のファイルにも使える一般形は次のとおり。

1. **バックアップを取る**: `git clone --mirror <url> backup.git`。履歴の書き換えは元に戻せない。
2. **新しいクローンで作業する**: `git filter-repo` は、安全のため、新規クローン以外では原則実行を拒否する。
3. **削除する**: `git filter-repo --path <パス> --invert-paths`。複数は `--path` を並べる。ディレクトリは末尾に `/` を付ける。リネーム前の旧パスも、別に指定しないと履歴に残る。
4. **`origin` を付け直す**: `git filter-repo` は `origin` を外す（上の `remote.origin.url` の控えはこのため）。`git remote add origin <url>` を実行する。
5. **強制 push する**: `git push --force --all` のあと `git push --force --tags`。
6. **他のクローンを作り直す**: 共同作業者・別マシンのクローンは、古い履歴を持つので、再クローンする。古い履歴を push し戻すと、削除したファイルが復活する。

### 注意

- **秘密情報なら、履歴の書き換えだけでは足りない**。リモートに push 済みの時点で外部に出たものとして扱い、発行元で無効化・再発行する。フォーク・PR 参照・GitHub のキャッシュには残りうる。文字列の置換は `--replace-text` を使う（[[Gotchas - Git & Vault Integrity]] の GAS デプロイ URL の項）。
- 全コミットの SHA が変わる。SHA を引用しているノートは、引用が失効する。
- 作業ツリーのファイルも消える。残すなら、先に退避して `.gitignore` に加える。
- `git push` の前に、送り先の公開範囲と送るコミットを確かめる（[[Gotchas - Agent Session Behavior]]）。
- 代替: BFG Repo-Cleaner。`git filter-branch` は非推奨。
