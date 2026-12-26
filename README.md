# slp-notes

Oversleep の学習メモ（Obsidian vault）。5つの領域に分ける。ノートは後から読み返して要点と理由が追える形で書く。強調やまとめ文は使わない。

## フォルダ構成

```
study-notes/
├── _index.md            目次。ノートを足したら1行追記する
├── _templates/          ノートの雛形（study-note.md）
├── AGENTS.md            書く・直すときの見直し項目。コミット前に読む
├── CLAUDE.md            AGENTS.md を読み込むだけ
├── assets/<領域>/       図と音源。本文とは分けて置く
├── math/                複素数と極座標
├── music-theory/        Open Music Theory を典拠にした理論ノートと、コード進行の練習
├── programming/         Rust、アロケータ、Excel と VBA、tmux
├── sound-design/        フィルタとシンセの仕組み、Ableton の操作
└── web/                 AWS が中心
```

## 索引

- `_index.md` — 全体の目次。領域ごとに見出しを切ってある。
- `music-theory/_index.md` — 理論ノートの作成順（4段階）と、まだ作っていない項目。
- `music-theory/コード進行/_index.md` — コード進行を自分で作るための練習ロードマップ（7段）。
- `web/aws/_index.md` — AWS のサービス比較と過去問の入口。

## 書き方

- 雛形は `_templates/study-note.md`。front matter（title, aliases, domain, tags, created, updated, status, prerequisites, related, sources）を埋める。
- ノートを足したら `_index.md` に1行追記する。領域の索引があるときはそちらにも追記する。
- 図は `assets/<領域>/` に SVG で置き、ノートから `![[assets/<領域>/xxx.svg]]` で参照する。
- `AGENTS.md` のチェックリスト（言い切りの例外、手順の再現性、出典）を通してからコミットする。
- 公開リポジトリなので、秘密情報と私的な内容は書かない。

Obsidian はこのリポジトリのルートをそのまま vault として開く。Android は GitSync、Windows は Obsidian の Git プラグインで同期する。
