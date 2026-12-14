---
date: 2026-12-12
description: "mermaid.js（v13 系の新しいパイプライン構成）で、diagram-class の構文解析後にレイアウトをインタラクティブに変える方法の提案。postLayout フックで座標を差し替える3段階案。AIの調査の要約（未検証）"
tags:
  - reference
  - mermaid
  - design
---

# mermaid.js（新版）で diagram-class のレイアウトをインタラクティブに変更する提案

2026-12-12、AI（別のコーディングセッション）に「mermaid.js のこのプロジェクトで、diagram-class に対して、構文解析後にインタラクティブにレイアウトを変更するなら、パイプラインにどんな変更を加えるか」を調べさせた結果の記録。対象は、`packages/` 配下に `core`・`shared`・`diagram-*`・`plugin-*` を持ち、`DESIGN §…` と `D<n>`（決定記録）を参照する構成のリポジトリ（リポジトリの場所と版は、元の出力に無く、未確認）。

**信頼度**: AI がソースを読んで書いた提案で、**レンダラ（`render/render.ts`）とエッジ再経路の関数は未読（unverified）**。コードは書いていない。

## 結論

パイプライン自体は変えず、**拡張プラグインの `postLayout` フック**でレイアウトを差し替える。ドラッグで得た座標はホスト側に持たせ、`mount()` の `rerender` で描き直す。構文解析は、テキストが同じならキャッシュを再利用する。純粋関数のパイプライン（DESIGN §1）の原則を崩さない。

## 今ある仕組み（AI の調査）

| 仕組み | 場所 | 使い道 |
|---|---|---|
| `postLayout` フック | `core/src/pipeline/draw.ts` の `laidOut()`、DESIGN §12.2 | レイアウト直後の `LayoutModel` を拡張が置き換える。`kind`・`diagram`・`units` は変えられない |
| `afterMount` の `{ source, rerender(text) }`（D833） | `plugin-interactions` の `fold.ts` | クリックで描き直す前例 |
| `LayoutNode.pin`（D784） | `core/src/layout/types.ts`、`shared/layout/pin.ts` の `pinFor` | ノード座標を固定する正式な入口 |
| `prepare` での parse キャッシュ | DESIGN §3 | テキストが同じなら、レイアウトと描画だけやり直す |
| 描画1回ごとの状態を `afterMount` へ渡す | `packages/mermaid/src/extensions.spec.ts:96` のテスト | モジュール状態を使わずにドラッグの状態を扱える見込み（実装は未読） |

## 提案: 3段階

1. **拡張プラグインで座標を差し替える（最小構成）**: `plugin-*` を新設するか、`plugin-interactions` に足す。`afterMount` でドラッグを拾い、ノード ID → 移動量の対応表を mount のコンテキストに持つ。`postLayout` で、移動量を `LayoutModel` のノード座標に足す。`diagram-class`・`core`・パイプラインは変えない。
2. **移動したノードにつながるエッジを引き直す**: ノードだけ動かすと、エッジの経路が古いまま残る。ダイアグラム間でコードをコピーしない規則があるため、引き直しは `core/layout` に共通関数として置くのが筋。
3. **恒久的な形として pin を使う**: `diagram-class` の `prepare` で `pinFor` を呼び、`LayoutNode.pin` を埋める。固定したノード以外を自動で配置し直す形になり、操作感が最も自然。**ただし、pin を読めるレイアウトエンジンがない**（`'pin'` を書くファイルはテスト以外に無く、DESIGN §6.1 の記述と一致）。段階3は、pin 対応のエンジンを新設するか、既存エンジン（layered・tree・compass・elk）に足すことが前提。

## 先に確認すべき点

1. **`ClassLayout.class` の扱い**: `prepare` が作る `ClassPrepared` を、レンダラがボックスの行や区切り線の描画に使う。「新しいモデルを作る `postLayout` フックはこれを落とす」とソースのコメントにある。拡張側は `{ ...layout, nodes }` のように、元の値を残して座標だけ差し替える。レンダラが座標を `LayoutModel` から読むのか `class` から読むのかは、`render/render.ts` で確認が要る。
2. **座標を渡す経路**: テキストに書かず `RenderOptions` などで渡すなら、公開 API の追加。class 構文に座標を書くなら、v12 の構文を変えるので、さらに重い判断。どちらも AGENTS.md の「Escalate decisions」に当たり、メンテナの判断と `v13/docs/decisions/D<n>.md` が必要。
3. **守るべき制約**: ドラッグの状態を、プラグインのモジュール状態（トップレベルの `let`）に置かない。DOM の処理は `afterMount` の中だけ（`core`・`shared`・`diagram-*` に持ち込まない）。SVG 出力は `SvgWriter` を通す。

## 未確認

- `render/render.ts` の座標の読み方、エッジ再経路の関数が `core` にあるか。
- 元の調査では、`pin` を探す検索がタイムアウトし、バックグラウンドで完了した（結果は上の段階3の記述）。コマンドの一部は、自動モードの判定が得られず実行されなかった。

## Related

- [[mermaid-cli]] — Mermaid の図を CLI でレンダリングするツール
- [[Agent開発-index]] — Agent開発のノート索引
