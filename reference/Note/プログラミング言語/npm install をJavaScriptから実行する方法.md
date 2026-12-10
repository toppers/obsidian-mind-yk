---
date: 2026-12-08
description: "npm install をCLIのサブプロセスにせず、JavaScriptから同等の処理を行う方法の比較 — @npmcli/arborist の reify()、@pnpm/core、nypm。AIの回答の要約（未検証）"
tags:
  - reference
  - tool
  - npm
  - javascript
---

# npm install をJavaScriptから実行する方法

2026-12-08、AIに「コマンドラインで `npm install` を実行する代わりに、JavaScriptのスクリプト上で同等の処理を実現する方法」を尋ねた回答の記録。**公式ドキュメントでの裏取りは未実施（unverified）**。サンプルコードも実行していない。

## 前提

- npm は v7 以降、公式のプログラマティック API を提供していない（回答の記述、TBC）。
- 「サブプロセスを起動せずに」を条件にすると、選択肢は Arborist になる。

## 選択肢

### 1. `@npmcli/arborist`（本命）

npm install の実体（依存関係の解決、`node_modules` の展開、`package-lock.json` の更新、ライフサイクルスクリプトの実行）を担う npm 公式のライブラリ。

```js
import Arborist from '@npmcli/arborist';

export async function runNpmInstall(targetDir) {
  const arb = new Arborist({ path: targetDir });
  await arb.reify();
}
```

- 利点: Node.js プロセス内で完結する。`node_modules` と lock の挙動が `npm install` とほぼ同じ。失敗を例外として扱える。
- 欠点: 依存パッケージの追加が必要で、数も多め。`.npmrc`（プライベートレジストリ認証、プロキシ）を反映するには、`@npmcli/config` などで設定を読み込んで渡す必要がある。

### 2. `@pnpm/core`

pnpm のインストールエンジンを JS から呼ぶ（`install()`、`mutateModulesInSingleProject()`）。高速でストア共有が効くが、生成物は pnpm 構造（`pnpm-lock.yaml`）で、npm 互換を前提にする場合は不向き。

### 3. `nypm`（UnJS）

```js
import { installDependencies } from 'nypm';
await installDependencies({ cwd: targetDir });
```

npm / pnpm / yarn / bun を自動判別する。ただし内部ではCLIをサブプロセスで起動するため、「CLI実行を避ける」目的には合わない。

## 選び方

| 優先したいこと | 選択 |
|---|---|
| サブプロセスをやめて JS で完結させる | `@npmcli/arborist` の `reify()` |
| 依存を増やさず、環境の npm・`.npmrc` と完全に一致させる | 現在の `spawn` による `npm install` を維持 |

## Related

- [[npm-check-updates]] — 同じく npm の依存管理まわりのツール
