---
title: Excel の基本操作と VBA
aliases: [Excel の基本操作と VBA, Excel, エクセル, VBA, マクロ, Excel ショートカット]
domain: programming
tags: [excel, vba, shortcut, spreadsheet, office]
created: 2026-11-14
updated: 2026-12-17
status: growing
prerequisites: [セル参照と数式, 相対参照と絶対参照, ワークシートとブックの違い]
related: []
sources:
  - Microsoft サポート（Excel のキーボード ショートカット）
  - Microsoft Learn（VBA リファレンス）
  - https://learn.microsoft.com/en-us/office/vba/api/excel.listobject
  - https://learn.microsoft.com/en-us/office/vba/api/excel.listrows.add
  - https://learn.microsoft.com/en-us/office/vba/api/excel.listobject.databodyrange
---

# Excel の基本操作と VBA

## ひとことで

ショートカットは「移動と選択」「入力と編集」「書式と表示」の3種類に分けて覚える。マクロは「どの範囲を」「どう変えるか」をVBAで書く。

## 使いどころ

基本設計の資料は、シートが増える、列が増える、改訂が入る、の繰り返しになる。手で毎回やっている作業は、ショートカットとマクロでほぼ消せる。

時間が減るのは、シートをまたぐ移動、数式の参照元をたどる作業、改訂履歴の更新だ。

## 前提となる知識

| 知っておくこと | なぜ必要か |
| --- | --- |
| セル参照（A1形式） | マクロで範囲を指定するときの基礎になる |
| 相対参照と絶対参照（`$`） | `F4` で切り替える。コピーしたときの挙動が変わる |
| ワークシートとブックの違い | `Worksheets` はシート、`Workbook` はファイル全体 |

## 本体の解説

### 1. よく使うショートカット

移動と選択（設計書では一番使う）:

| キー | 動作 |
| --- | --- |
| `Ctrl` + 矢印 | データの端まで移動 |
| `Ctrl` + `Shift` + 矢印 | 端まで範囲選択 |
| `Ctrl` + `PageUp` / `PageDown` | シートの切り替え |
| `Ctrl` + `Home` | A1 に戻る（ウィンドウ枠の固定中は、固定していない範囲の左上） |
| `F5`（`Ctrl` + `G`） | セル番地を指定して移動 |
| `Ctrl` + `[` / `Ctrl` + `]` | 参照元 / 参照先のセルを選択（数式の追跡。参照先はアクティブなシート内だけ） |

入力と編集:

| キー | 動作 |
| --- | --- |
| `F2` | セルの編集 |
| `Ctrl` + `Enter` | 選択範囲すべてに同じ値を入れる |
| `Alt` + `Enter` | セル内で改行 |
| `Ctrl` + `D` / `Ctrl` + `R` | 上 / 左のセルをコピーして埋める |
| `Ctrl` + `;` | 今日の日付（改訂日入れに便利） |
| `Ctrl` + `:` | 現在時刻（JIS 配列の場合。US 配列では `Ctrl` + `Shift` + `;`） |

書式と表示:

| キー | 動作 |
| --- | --- |
| `Ctrl` + `1` | セルの書式設定 |
| `Ctrl` + `Shift` + `3` | 日付形式 |
| `Ctrl` + `Alt` + `V` → `V` → `Enter` | 値だけ貼り付け（書式を持ち込まない） |
| `Ctrl` + `Shift` + `L` | オートフィルタの切り替え |
| `Alt` + `Shift` + `→` / `←` | 行のグループ化 / 解除（章の折りたたみ） |
| `F4` | 数式の編集中に、参照の形を切り替え（`A1` → `$A$1` → `A$1` → `$A1` → `A1`）。編集中でないときは直前の操作の繰り返しになる |

### 2. マクロの基本

`Alt` + `F11` で VBA エディタ、`Alt` + `F8` でマクロ一覧になる。マクロを含むブックは `.xlsm` で保存する。

最小の形はこれだけ。

```vb
Sub サンプル()
    Dim ws As Worksheet
    Dim lastRow As Long

    Set ws = ThisWorkbook.Worksheets("Sheet1")
    lastRow = ws.Cells(ws.Rows.Count, 1).End(xlUp).Row   ' A列の最終行
    ws.Range("B2:B" & lastRow).Value = "未確認"
End Sub
```

押さえるポイントは3つ。

`Cells(Rows.Count, 1).End(xlUp).Row` は、A列の最終行を下から上に探す定番の書き方になる。`UsedRange` は書式だけの空セルまで拾うので、最終行の判定には向かない。

`Application.ScreenUpdating = False` を処理の前に入れ、最後に `True` に戻すと、大量のセルを触るときに目に見えて速くなる。

`On Error GoTo` でエラー処理を入れる。シート名の取り違えなどは、実行して初めてエラーになる。エラーのときの飛び先を決めておき、そこで画面更新を `True` に戻してから、どこで失敗したかをメッセージで出す。

### 3. よく書くマクロ

目次シートを自動で作る。基本設計では、シート名の一覧とリンクがそのまま目次になる。

```vb
Sub 目次を作る()
    Dim ws As Worksheet
    Dim toc As Worksheet
    Dim i As Long

    On Error Resume Next
    Set toc = ThisWorkbook.Worksheets("目次")
    On Error GoTo 0

    If toc Is Nothing Then
        Set toc = ThisWorkbook.Worksheets.Add(Before:=ThisWorkbook.Worksheets(1))
        toc.Name = "目次"
    End If

    toc.Cells.Clear
    toc.Range("A1").Value = "シート一覧"
    i = 3
    For Each ws In ThisWorkbook.Worksheets
        If ws.Name <> toc.Name Then
            toc.Hyperlinks.Add _
                Anchor:=toc.Cells(i, 1), _
                Address:="", _
                SubAddress:="'" & ws.Name & "'!A1", _
                TextToDisplay:=ws.Name
            i = i + 1
        End If
    Next ws
End Sub
```

全シートの同じ位置に改訂日を入れる。

```vb
Sub 改訂日を入れる()
    Dim ws As Worksheet
    Application.ScreenUpdating = False
    For Each ws In ThisWorkbook.Worksheets
        If ws.Name <> "目次" Then
            ws.Range("H2").Value = Date
        End If
    Next ws
    Application.ScreenUpdating = True
End Sub
```

複数シートの表を1枚に集める（列構成が同じ場合だけ使う）。各シートの1行目は見出しとみなして飛ばす。前回までに作った `集計_` シートは、集め直さないように除外する。

```vb
Sub 全シートを集計()
    Dim ws As Worksheet, dst As Worksheet
    Dim lastRow As Long, dstRow As Long

    Set dst = ThisWorkbook.Worksheets.Add
    dst.Name = "集計_" & Format(Now, "yyyymmdd_hhmm")

    For Each ws In ThisWorkbook.Worksheets
        If Left(ws.Name, 3) <> "集計_" And ws.Name <> "目次" Then
            lastRow = ws.Cells(ws.Rows.Count, 1).End(xlUp).Row
            If lastRow >= 2 Then
                dstRow = dst.Cells(dst.Rows.Count, 1).End(xlUp).Row + 1
                ws.Range("A2:A" & lastRow).EntireRow.Copy
                dst.Cells(dstRow, 1).PasteSpecial xlPasteValues
            End If
        End If
    Next ws
    Application.CutCopyMode = False
End Sub
```

テーブル（`ListObject`）を使うと、最終行を `End(xlUp)` で探す必要は無くなる。`ListRows.Add` は位置を省略すると表の末尾へ行を足す。データの範囲は `DataBodyRange`（見出しを除いた値の範囲）で取れる。空の表では `DataBodyRange` が `Nothing` を返すことがあるので、行の追加は `ListRows.Add` 側に寄せる。

## 具体例・コード

基本設計でよく出る作業と、その打ち方の対応。

| やりたいこと | 手順 |
| --- | --- |
| 表の値だけを別シートに移す | `Ctrl` + `Alt` + `V` → `V` → `Enter` |
| 数式の参照元を確認する | `Ctrl` + `[` で参照元へ飛ぶ |
| 章ごとに折りたたむ | 行を選んで `Alt` + `Shift` + `→` |
| 改訂日を今日にする | `Ctrl` + `;` |
| 数式を一括で確認する | `Ctrl` + `Shift` + `@`（US 配列では `Ctrl` + `` ` ``）で数式表示、もう一度で戻る |

## つまずきポイント

- 「`UsedRange` で最終行が取れる」は間違い。書式だけのセルまで含まれるので、実際のデータより下を指すことがある。
- 「数式はそのままコピーしてよい」は間違い。相対参照のままだと行や列がずれるので、`F4` で絶対参照にする。
- 「マクロは `.xlsx` に保存できる」は間違い。マクロは `.xlsm` でないと保存されない。
- 「シート名で参照すれば安全」は間違い。シート名が変わると実行時エラーになる。VBA エディタで付けたコード名（`Sheet1` など）で参照すれば、名前を変えても動く。
- 「画面更新を切らなくても同じ」は間違い。数千行を触ると待ち時間が目に見えて変わる。

## 疑問・TODO

- [ ] （実機）Power Query で複数シートの統合を置き換えられるか試す
- [ ] （実機）改訂履歴を自動で追記するマクロを書く

## 関連ノート

- [[Kubernetes の概要]] — 業務システムの構成を読む側の知識として

## 出典

- Microsoft サポート: Excel のキーボード ショートカット
- Microsoft Learn: Visual Basic for Applications リファレンス
- https://learn.microsoft.com/en-us/office/vba/api/excel.listobject
- https://learn.microsoft.com/en-us/office/vba/api/excel.listrows.add
- https://learn.microsoft.com/en-us/office/vba/api/excel.listobject.databodyrange
