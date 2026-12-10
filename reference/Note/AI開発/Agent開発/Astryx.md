---
date: 2026-12-02
description: "meta/astryx — Meta製の React 19+ / StyleX ベースのデザインシステムの基本的な使い方（導入・CSS順序・Theme・CLI）。出典はAIの回答（未検証）"
tags:
  - reference
  - tool
  - react
---

# Astryx（meta/astryx）

https://github.com/meta/astryx — Meta 製の React 19+ / StyleX ベースのデザインシステム。公式ドキュメント: https://astryx.atmeta.com 、Storybook: https://astryx.atmeta.com/storybook/ 、Sandbox（ブラウザ上で試用）: https://astryx.atmeta.com/sandbox/

> [!note] 出典と確度
> 以下は、2026-12-02 に取り込んだ AI の回答の控え（公式ドキュメントとの照合は未実施 (unverified)）。ニュース記事は [[Meta Open-Sources Astryx, its Agent-Ready React Design System]] にある。`@astryxdesign/cli` は、回答の時点でグローバルインストール済み。

## 前提条件

- React 19 以上（`react` / `react-dom` が peerDependencies）
- Node.js 22.13.0 以上（CLI 利用時）
- ビルドプラグイン不要。StyleX で書かれたビルド済み CSS と、型付きの React コンポーネントを、そのままインポートする。

## 導入（Quick Start）

```
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
npx @astryxdesign/cli init
```

- テーマは `neutral` のほか `butter`・`chocolate`・`matcha`・`stone`・`gothic`・`y2k` の 7 種類（`@astryxdesign/theme-*`）。
- `init`（初回のみ）は、対話なしでセットアップ手順を表示し、プロジェクトの `AGENTS.md` / `CLAUDE.md` に Astryx のガイドを書き出す。

## アプリへの組み込み（Next.js / Vite など共通）

### 1. CSS を順番どおりにインポートする

`@layer` のカスケード順を保つため、次の順で読み込む（例: `globals.css`）。

```css
@import '@astryxdesign/theme-neutral/fonts.css';
@import '@astryxdesign/core/reset.css';
@import '@astryxdesign/core/astryx.css';
@import '@astryxdesign/theme-neutral/theme.css';
```

Tailwind と併用する場合は `@astryxdesign/core/tailwind-theme.css` も追加し、`@layer` 宣言を先頭に置く（詳細は `astryx docs styling-libraries/tailwind`）。

### 2. `<Theme>` プロバイダーでラップする

```tsx
'use client'; // Next.js App Router の場合

import {Theme} from '@astryxdesign/core/theme';
import {neutralTheme} from '@astryxdesign/theme-neutral/built';

export function Providers({children}: {children: React.ReactNode}) {
  return <Theme theme={neutralTheme}>{children}</Theme>;
}
```

Next.js の `Link` と連携する場合は、`<LinkProvider component={Link}>` も内側に入れる。

### 3. コンポーネントを使う

```tsx
import {Button} from '@astryxdesign/core/Button';

export default function Page() {
  return <Button label="Hello Astryx" variant="primary" />;
}
```

ビルドツールなしの単一 HTML（CDN）で試すなら、`astryx template --cdn` でテンプレート（`cdn.template.html`）を生成できる。

## CLI（`astryx`）のよく使うコマンド

プロジェクト内では、そのプロジェクト側の CLI のバージョンが自動で呼ばれる。

| コマンド | 用途 |
|---|---|
| `astryx component --list` | 利用可能なコンポーネント（150+）の一覧 |
| `astryx component Button` | 指定コンポーネントの props・バリアント・使用例 |
| `astryx build "<作りたいUI>"` | 目的に合うページテンプレートや構成部品の提案 |
| `astryx template --list` | ページ／ブロックテンプレートの一覧（dashboard、settings など） |
| `astryx template dashboard` | テンプレートのソースコードを出力 |
| `astryx search <キーワード>` | コンポーネント・フック・ドキュメント・テンプレートを横断検索 |
| `astryx docs` / `astryx docs theme` / `astryx docs tokens` | 設計指針・テーマ・デザイントークンのリファレンス |
| `astryx swizzle Button` | コンポーネントのソースをプロジェクト内にコピーして直接カスタマイズ |
| `astryx doctor --built .` | プロジェクト設定と実装コードの診断 |
| `astryx mcp` | CLI の全機能を stdio 経由の MCP サーバーとして提供 |

## Related

- [[Meta Open-Sources Astryx, its Agent-Ready React Design System]] — ニュース記事のクリップ
- [[react-best-practices]]
- [[react-doctor]]
- [[Agent開発-index]]
