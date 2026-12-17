---
title: Cosmopolitan Libc
aliases: [Cosmopolitan, Cosmopolitan Libc, APE, Actually Portable Executable, cosmocc, llamafile, redbean]
domain: programming
tags: [c, portable, binary, toolchain]
created: 2026-12-12
updated: 2026-12-17
status: growing
related: []
sources:
  - https://justine.lol/cosmopolitan/index.html
  - https://github.com/jart/cosmopolitan
  - https://github.com/jart/cosmopolitan/releases/tag/5.0.0
  - https://raw.githubusercontent.com/jart/cosmopolitan/master/libc/calls/fcntl.c
---

# Cosmopolitan Libc

## ひとことで

C/C++ を1回ビルドするだけで Linux・macOS・Windows・BSD で動く実行ファイルにする libc。VM を挟まず、ファイル自体が各 OS の形式を兼ねる。

## 使いどころ

OS ごとにビルドし直す手間が消える。配るのは1ファイルで済み、利用者は展開もインストールもしなくていい。llamafile や redbean のように、モデルやサーバーを1ファイルに詰めて配る道具がこれで作られている。

ただし担当できる範囲は POSIX の内側に限られる。GUI も GPU も無いので、コマンドラインの道具、小さなサーバー、持ち歩くツールが主な舞台だ。

## 前提となる知識

| 用語 | 一言の説明 |
| --- | --- |
| ELF / PE / Mach-O | Linux、Windows、macOS の実行ファイル形式。それぞれ先頭のヘッダが違う |
| ABI | 関数の呼び方や引数の渡し方の約束。OS ごとに差がある |
| システムコール | OS に仕事を頼む入口。番号も呼び方も OS ごとに違う |
| libc | C の標準関数を提供する土台。Cosmo はこれを丸ごと作り直している |

## 本体の解説

### APE の仕組み

APE（Actually Portable Executable）は、1つのファイルに複数の形式のヘッダを同居させた polyglot である。ファイルの先頭に shell script として読める行を置き、そのあとに ELF と PE の両方のヘッダを置く。どの OS も自分の形式だと思って読み始められる位置に、自分のヘッダがある。

中身は zip で、必要なデータを実行ファイル自身から読む。だから実行ファイル1つで完結し、隣にライブラリを置く必要がない。

起動時にバイナリを書き換えて OS ごとの差を吸収する仕掛けもあったが、v5.0 でコンパイラの出力するアセンブリを書き換える方式に変わった。TLS の値を関数呼び出しで取る形にして、起動時の改変を無くしている。

### Cosmo が埋めている差

OS ごとに違う部分を、libc の内側で吸収する。システムコールの番号、パスの扱い、スレッドの実装、ファイルロックの挙動。アプリ側は POSIX の関数を呼ぶだけでよい。

v5.0 では、Windows 用の fcntl によるファイルロックがまともになり、SQLite が動くようになった。SQLite は POSIX の advisory lock（`F_SETLK` / `F_SETLKW` / `F_GETLK`）でレコード範囲を取る。Cosmo はそれを `__fcntl_lock` へ渡し、Windows では POSIX ロックのポリフィルで受ける。実装の範囲は SQLite が使う分に限られ、ロックに穴を開ける操作などは `ENOTSUP` を返す。C11 の threads API も入り、malloc と realloc はスレッドごとに伸びる実装になった。

### 動く範囲と動かない範囲

動くのは Linux、macOS、Windows、FreeBSD、NetBSD、OpenBSD、そして BIOS。同じ実行ファイルがそのまま動く。

動かないのは、GUI、GPU、OS 固有のドライバ、カーネルモジュール。あくまで POSIX の範囲を各 OS の上で native に動かす道具で、OS の機能を全部包んでいるわけではない。

### v5.0 の変更

`errno` がシンボルから定数になり、`switch` で直接分岐できるようになった。`fscanf` は POSIX 準拠になり、`open_memstream` や C11 threads も入った。ビルド環境は GCC 16.2 と LLVM 23 に上がっている。

## 具体例・コード

```
cosmocc -O2 hello.c -o hello.com
./hello.com
```

`hello.com` は Linux でも macOS でも Windows でも動く。中身は同じで、変わるのは名前だけだ。Linux と macOS は拡張子を見ないが、Windows の cmd や PowerShell から起動するには `.com` か `.exe` が要る。

ape を読み込む側の例として、llamafile はモデルの重みを同じ zip に詰めている。実行すると自分自身から重みを取り出して推論するので、Python も CUDA も入れずに動く。

## つまずきポイント

- 「JVM のように実行環境を入れる必要がある」は間違い。出力はネイティブの機械語で、ランタイムを挟まない。
- 「GUI アプリも同じ1ファイルで動く」は間違い。動くのは POSIX の範囲で、GUI と GPU は対象外。
- 「どんな C ライブラリでもそのまま使える」は間違い。Cosmo の libc が実装している範囲に限られ、外部のライブラリは移植が要ることがある。
- 「1ファイルだから小さい」は間違い。複数 OS のヘッダとデータを持つので、素のバイナリより大きくなる。
- 「BIOS で動くというのは EFI のこと」は間違い。EFI だけでなく、古い BIOS からも起動できる形になっている。

## 疑問・TODO

- [ ] （実機）llamafile が重みを zip から読むときのメモリ配置を、実際に1ファイル作って確認する。

## 関連ノート

- [[tmux の操作と設定]] — 同じく、手元の道具を1つで済ませる話。

## 出典

- https://justine.lol/cosmopolitan/index.html
- https://github.com/jart/cosmopolitan
- https://github.com/jart/cosmopolitan/releases/tag/5.0.0
- https://raw.githubusercontent.com/jart/cosmopolitan/master/libc/calls/fcntl.c
