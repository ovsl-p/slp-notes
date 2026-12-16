---
title: tmux の操作と設定
aliases: [tmux, tmux の使い方, tmux.conf, 端末多重化]
domain: programming
tags: [tmux, terminal, ssh, cli]
created: 2026-12-10
updated: 2026-12-14
status: growing
prerequisites: [SSH の基本, シェルの基礎]
related: []
sources:
  - https://man7.org/linux/man-pages/man1/tmux.1.html
  - https://github.com/tmux/tmux/wiki
---

# tmux の操作と設定

## ひとことで

tmux は、SSH が切れても端末の作業を残せる多重化ツール。操作は prefix（既定は C-b）から始まり、数行の設定で使いやすくなる。

## 使いどころ

利点は、プロセスがサーバー側で生き続けることにある。ssh が切れても、長時間のビルドやログ追尾は止まらない。

使う場所は SSH 先のサーバーが中心になる。1つの接続の中でウィンドウやペインを分けられるので、作業の切り替えにも向く。

## 前提となる知識

| 用語 | 一言の説明 |
| --- | --- |
| セッション | tmux が保持する作業のまとまり。デタッチしても残る |
| ウィンドウ | セッション内の画面。ブラウザのタブに近い |
| ペイン | ウィンドウを分割した1区画 |
| prefix | 各操作の前に押すキー。既定は C-b |
| デタッチ | セッションを残したまま tmux から離れること |

## 本体の解説

### セッションが生き残る仕組み

セッションはサーバー側のプロセスが持つので、接続が切れても消えない。

SSH 先で `tmux new -A -s main` と打つと、セッションがあれば繋ぎ、無ければ作る。`-A` が attach か new かを自動で判定する。

デタッチは `C-b d` で行う。復帰は `tmux attach -t main`、一覧は `tmux ls` で見る。

### prefix を押してからキーを押す

既定の操作はすべて、prefix を押して離してから、続けてキーを押す。

同時押しではない。C-b を押し終えてから次のキーを押す。

### ウィンドウの操作

ウィンドウは、作る、移る、消すの3つを覚えれば足りる。

| キー | 動作 |
| --- | --- |
| c | 新規ウィンドウ |
| , | 名前変更 |
| & | ウィンドウ削除（確認あり） |
| n / p | 次 / 前 |
| l | 直前のウィンドウ |
| 0-9 | 番号で移動 |
| w | ウィンドウ一覧 |

セッションは s で一覧し、$ で名前を変える。D はクライアントを選び、( ) はクライアントを切り替える。

### ペインの操作

ペインは分割して、o か矢印キーで移動する。

| キー | 動作 |
| --- | --- |
| % | 左右に分割 |
| " | 上下に分割 |
| o | 次のペインへ移動 |
| 矢印キー | ペイン移動（連打可） |
| z | ズーム |
| x | ペイン削除（確認あり） |
| { } | ペイン入れ替え |
| Space | レイアウト切替 |
| ! | ペインをウィンドウに切り離す |
| q | ペイン番号表示 |

コマンドでは join-pane、move-pane、break-pane、swap-pane、resize-pane、rotate-window が使える。分割を崩さずに1枚だけ大きくしたいときは、z でズームして戻すのが速い。

### コピーモードと貼り付け

スクロールバックを読むにはコピーモードに入る。

`[` で入り、PageUp（tmux のキー名では PPage）でも上方向に入れる。`]` で貼り付け、`#` でバッファ一覧、`=` でバッファ選択を開く。mode-keys の既定は emacs で、vi 風にしたいときは `setw -g mode-keys vi` を入れる。

`set -g mouse on` を入れると、ドラッグ選択が tmux 側のコピーになる。端末側の選択に戻したいときは Shift を押しながらドラッグする。

### 既定値と変えどころ

番号の起点、履歴量、マウスの3つは、変えると効果が大きい。値は tmux 3.5a を空の設定で起動して確認した。

| 項目 | 既定値 |
| --- | --- |
| prefix | C-b |
| escape-time | 10 |
| history-limit | 2000 |
| base-index / pane-base-index | 0 / 0 |
| mouse | off |
| status | on |
| status-interval | 15 |
| display-time | 750 |
| renumber-windows | off |
| set-clipboard | external |
| aggressive-resize | off |

base-index を 1 にすると、キーボードの左端の 1 からウィンドウを選べる。history-limit は 2000 だと長いログが流れて消えるので、増やす価値がある。

escape-time は、Esc を単独で押したときに待つミリ秒。3.5 の既定は 10 で、すでに短い。

### コマンドから同じことをする

キー操作は、コマンドでも同じことをできる。スクリプトや cron から扱うならこちらを使う。

| コマンド | 働き |
| --- | --- |
| tmux new -d -s <名前> | 画面を開かずにセッションを作る |
| tmux ls | セッション一覧 |
| tmux attach -t <名前> | セッションに入る |
| tmux kill-session -t <名前> | セッションを終わらせる |
| tmux send-keys -t <対象> '文字列' Enter | キー入力を送る。`-l` を付けると文字列をそのまま送る |
| tmux capture-pane -p -t <対象> | 画面の中身を標準出力に出す |
| tmux wait-for -S <名前> | 合図を送る。待つ側は、この合図が来た時点で進む |
| tmux wait-for <名前> | 合図が来るまで待つ |
| tmux wait-for -L <名前> / -U <名前> | チャネルをロック / 解除する。ロック中にもう一度 `-L` すると、`-U` で解放されるまで待つ |
| tmux display-message -p '<書式>' | `#S`（セッション名）や `#P`（ペイン番号）を展開して出す |
| tmux run-shell '<コマンド>' | tmux の外のコマンドを実行する |
| tmux set-hook -g <イベント> '<コマンド>' | イベントに反応させる |

send-keys と capture-pane を組むと、対話的なコマンドを外から回せる。実行して、画面を読んで、次の入力を送る、という流れで回す。

### 設定はどこに書くか

設定は `~/.tmux.conf` に置く。反映は `tmux source-file ~/.tmux.conf` で、セッションの中からなら `:source-file` を打つ。

`set -g` は全セッション共通の既定を変える。ウィンドウ範囲の既定は `setw -g`、サーバー範囲の既定は `set -s` で、tmux は option 名から範囲を推測するので `set -g` でも通る。history-limit のような項目は、変えたあとに作ったペインから反映される。いま開いているペインの履歴は増えない。

tmux 自体の設定ではないが、`~/.bashrc` に別名を置くと入るのが速い。何度打っても同じ場所に戻る。

```
# tmux: attach to the "up" session, creating it if needed. `tx work` picks another name.
tx() { tmux new -A -s "${1:-up}"; }
```

引数なしで打つと `up` に繋ぐ。`tx work` のように名前を付けると、その名前のセッションを作るか繋ぐ。alias は展開後のコマンドの末尾に引数を足すだけで、途中の位置へ差し込めないので、名前に応じて変えるなら関数にする。

`alias tmux='tmux new -A -s up'` のように本体を上書きすると、`tmux ls` が `tmux new -A -s up ls` に化けて壊れる。別名を分けるか、引数なしのときだけ差し替える関数にする。

## 具体例・コード

設定ファイルには次のように書く。

```
set -g prefix C-a
unbind C-b
bind C-a send-prefix
set -g mouse on
set -g base-index 1
setw -g pane-base-index 1
set -g history-limit 50000
set -g renumber-windows on
set -g default-terminal "tmux-256color"
set -g status-style "bg=colour236 fg=colour250"
set -g status-left "#[bold]#S "
bind | split-window -h
bind - split-window -v
```

prefix を変えるときは、新しい prefix を set してから古い C-b を unbind する。`unbind C-b` は既定の `C-b send-prefix`（prefix をシェルへ渡す割り当て）も消すので、新しい prefix に `send-prefix` を張り直す。張り直さないと、C-a をシェルの行頭移動に渡せない。renumber-windows を on にすると、ウィンドウを消したあとに番号が詰まる。

ログイン時に1回だけ叩く形はこうなる。

```
if ! tmux has-session -t main 2>/dev/null; then
  tmux new-session -d -s main
fi
tmux attach -t main
```

外から作業を流し込むときは、この2行で足りる。

```
tmux send-keys -t main:0.0 'make test' Enter
tmux capture-pane -p -t main:0.0 | tail -20
```

## つまずきポイント

- 「prefix と c を同時に押す」は間違い。prefix を押して離してから c を押す。
- 「ウィンドウは 1 から始まる」は間違い。base-index の既定は 0 で、1 にするには設定が要る。
- 「ペインの番号は base-index で決まる」は間違い。ペインは pane-base-index が決め、既定は 0 で始まる。
- 「mouse on にするとドラッグ選択は端末側のまま」は間違い。tmux 側のコピーになる。端末側に戻すときは Shift を押しながらドラッグする。
- 「ssh が切れるとセッションも終わる」は間違い。サーバー側でプロセスが生き続けるので、tmux attach で戻れる。
- 「escape-time の既定は 500」は間違い。3.5 では 10。500 は 3.4 以前の値で、そのまま写すと Esc が鈍る。
- 「history-limit を変えると開いているペインにも反映される」は間違い。反映されるのは、変えたあとに作ったペインだけだ。
- 「alias の行を消して関数に書き換えれば済む」は間違い。同じ端末のシェルに別名が残っていると、`tx() {` の行頭が別名で展開されて構文エラーになる。`unalias tx` してから `source ~/.bashrc` する。
- 「`wait-for -L` で合図を待つ」は間違い。`-L` が取るのはチャネルのロックで、合図（`-S`）を待つのはオプション無しの `wait-for <名前>`。ロックが埋まっていれば `-L` も `-U` まで待つ。

## 疑問・TODO

- [ ] （実機）長時間のビルドを流したまま、ssh を切って復帰する流れを実機で1回通す。
- [ ] （実機）set-hook で通知を出す使い方を、実際のイベント名で確かめる。

## 関連ノート

- なし

## 出典

- https://man7.org/linux/man-pages/man1/tmux.1.html
- https://github.com/tmux/tmux/wiki
