---
title: Zebra 3 の仕組み
aliases: [Zebra 3 の仕組み, Zebra 3, Zebra3, u-he Zebra 3, Zebra 3 とは]
domain: sound-design
tags: [synth, zebra3, synthesis, modulation, physical-modeling, fm, wavetable, additive]
created: 2026-12-26
updated: 2026-12-30
status: growing
prerequisites: [倍音と非整数倍音, エンベロープ, LFO, フィルタ]
related: ["[[Zebra 3 の音作りレシピ]]", "[[グラニュラーシンセの仕組み]]", "[[フィルタの前提知識]]"]
sources:
  - u-he, "Zebra 3 | u-he", https://u-he.com/products/plug-ins/zebra3/
  - u-he, "Zebra 3 User Guide" Version 3.0.1 (2026-07-07), https://u-he.com/downloads/manuals/plugins/zebra3/Zebra3%20user%20guide.pdf
  - u-he, "Zebra 3 Release Notes", https://u-he.com/products/synths/zebra3/release-notes/
  - u-he, "Zebra 3 Releases", https://u-he.com/products/plug-ins/zebra3/releases/
---

# Zebra 3 の仕組み

## ひとことで

Zebra 3 は、仮想アナログ、物理モデリング、デジタル合成を1つの格子状のラックにまとめたシンセだ。音の材料を自由に並べ、レーンの順に信号を流して音を作る。

## 使いどころ

- 木、金属、ベルのような非整数倍音（基音の整数倍に並ばない成分）を含む音を作るとき。
- 弦、フルート、調律された打楽器を、Exciter と共鳴体の組み合わせで作るとき。
- 時間とともに音色が移り変わるパッドやテクスチャを、MSEG や Vector で作るとき。
- オシレータの練習だけなら、無料の Zebralette 3 で足りる。

向かない場面は次のとおり。

- リアルなピアノやオーケストラの再現。サンプル音源や専用の物理モデリング楽器のほうが早い。
- サンプルの再生そのもの。.wav は波形として取り込めるが、3.0.0 のリリースノートでは実験的と書かれている。
- 細かい粒を設計するグラニュラー。FX の Texture で粒は扱える。
- 重い Unison や多くの声を使う場面。3.0.0 のリリースノートではマルチコア未対応と書かれている。

2026年12月時点の製品版は 3.0.2 で、このノートが参照した公式ユーザーガイドは 3.0.1 である。3.0.0 のリリースノートの既知の問題には Zebralette 3 のプリセットを読み込むアダプタが未完成とある。3.0.1 のガイドは直接読み込めると書き、3.0.1 と 3.0.2 の変更履歴に解決の記載はない。

## 前提となる知識

| 知っておくこと | なぜ必要か |
| --- | --- |
| 倍音と基音 | 整数倍か非整数倍かで、楽音と金属的な音が分かれるため |
| エンベロープ（ADSR） | 音量や音色が時間でどう変わるかを、声ごとに決めるため |
| LFO | ビブラートやうねりなど、周期的な揺らぎを作るため |
| フィルタとカットオフ | 帯域を削って音色を整える基本操作が、全モジュールの前提になるため |
| ポリフォニック（声ごとの処理） | Send や Key Follow が音ごとに違う値を持つ理由を理解するため |

フィルタの用語は [[フィルタの前提知識]] にある。

## 本体の解説

### 1. 全体像: 音が通る道

![[assets/sound-design/zebra3-signal-flow.svg]]

**Zebra 3 の音は、レーン単位で作られ、最後に全体で仕上げられる。**

Generator Rack は音を作るメイン格子で、レーンは4本ある。モジュールは右クリックで入力レーン（Same / Lane 1–4）を選び、信号はレーンを上から下へ流れる。Osc、Noise、Exciter は上のレーンの信号をそのまま通すので、積むだけでミックスされる。Filter は B 入力でオーディオレートのモジュレーションを受ける。

Lane Mixer はレーンごとに Mute、FX バス選択、Pan と Pan モード、Amp Envelope の選択、Volume とそのモジュレーションを持つ。FX Grid は全体で共有され、Main と Bus 1–3 の4バスで構成される。Main から Send 1–3 へ送る量は声ごとに決まる。

画面には、追加したモジュールだけが現れる。この仕組みを適応型 UI と呼ぶ。使ったモジュレータも右のラックに現れ、モジュールグループは4つまで保存できる。

### 2. Zebra 2 からの作り直し

公式は Zebra 3 を「Zebra 2 への機能追加ではなく、ゼロから作り直した（rebuilt from the ground up）」と説明する。

| 観点 | 内容 |
| --- | --- |
| 合成方式 | 仮想アナログ、物理モデリング、デジタル合成を1つのシンセで扱える |
| 波形 | 1つのオシレータに最大16本の曲線を持たせ、曲線の間をなめらかに移れる |
| 物理モデリング | Exciter、Comb、Modal Resonator で、叩く、擦る、共鳴する過程を組める |
| 配線 | モジュールの順序と入力レーンを、レーン内で自由に変えられる |
| モジュレーション | ほぼすべてのパラメータが対象で、MSEG、Mapper、Math、Pitch も源に使える |
| エフェクト | Texture（granular とリバーブ）を含む FX Grid を、4バスで使える |
| 演奏と形式 | MPE、マイクロチューニング、MTS-ESP に対応し、CLAP / VST3 / AU / AAX で動く |
| プリセット | ファクトリプリセットが1,200以上あり、Zebralette 3 のプリセットも読み込める |

### 3. 音の材料

#### 音源

- Osc（4基）: 曲線を手描きして波形を作る。曲線は時間波形としても、1024本の高調波を持つスペクトルとしても読める。Renderer は Wavetable か Additive を選ぶ。
- FM Osc（FMO、4基）: キャリアと内部の正弦モジュレータの2オペレータで FM 音を作る。オーディオ入力を3つ目のオペレータとして足せる。
- Noise: 9タイプのノイズで、息、擦れ、粒状の質感を作る。1発だけ鳴らせば Exciter の代わりにもなる。
- Exciter: 共鳴体、フィルタ、Comb を励起するインパルスを出す。Stiffness を0にすると柔らかい接触になり、上げるとクリックが強まる。

#### 共鳴体

- Filter: 13モデルから選び、帯域を削って音色を整える。各モデルに最大12の応答がある。
- Comb: 短い遅延のフィードバックで倍音列を作る。弦、フルート、調律された打楽器を作りやすい。Dissonant は金属的で、Blown はフルートやホルンを狙うときに使う。
- Modal Resonator: 物体が持つ複数のモードに入力を応答させ、物体そのものの響きを作る。Density は8〜256で、ガラス的な音には減らす。
- EQ、Distortion、Wavefolder、Ring Modulator: 倍音を整え、足し、折り返し、変調して、共鳴後の音色を加工する。

Comb と Modal Resonator は、定常信号を入れると非常に大きな音が出ることがある。ガイドも注意している。

#### 時間

- Envelope（4基）: ADSR で音量や音色の時間変化を作る。LFO、MSEG、Mapper、鍵盤の動き、ノートのリリースでもトリガーできる。
- LFO（4基）: 周期的な揺らぎを作る。
- MSEG（4基）: 1基あたり最大8本の曲線をモーフし、ループを持つ。ADSR から LFO まで形を変えられる。
- Mapper（4基）: 最大128値の変換表で、音階のずれ、ラウンドロビン、ピッチの列を作る。
- Math（4基）: 2つの源を計算して混ぜ、LFO の単純な繰り返しでは足りない段階や確率的な変化を作る。
- Pitch（4基）: Key Follow の代わりに Pitch Source として選び、グライド、ビブラート、クオンタイズを担う。Pitch 2–4 は Pitch 1 の設定を引き継ぐ。

#### 混ぜる

- Mix 2in1 / 4in1 / 4in4: 複数の入力の混ぜ方を決める。4in1 には Sum / Scan / Vector があり、Vector はノートごとに A から E へ混ぜ方を動かす。

オシレータと Noise は上のレーンの信号を通すので、混ぜるだけならミキサーを置かなくてよい。

#### 仕上げ

- FX Grid: Reverb（CLASSIC / LUSH）、Texture、Delay、8-Tap Delay、ModFX（Chorus / Flanger / Phaser）、Compressor、EQ で全体を仕上げる。Texture は granular の後にリバーブを通し、Freeze で入力を止められる。
- Send 1–3: Main から他のバスへ送る量を決める。Key Follow で高音だけリバーブを多くするような使い方ができる。

### 4. 音を4つの質問に分ける

| 質問 | 見るもの | 担当するモジュール |
| --- | --- | --- |
| 音程はあるか。倍音は整数倍か | スペクトル。整数倍なら楽音、非整数なら木・金属・ベル | Osc、FMO、Modal Resonator、Comb |
| アタックは何でできているか | 最初の数ミリ秒。クリック、ノイズ、共鳴の立ち上がり | Exciter、Noise、Envelope |
| 減衰はどう落ちるか | 長さと形。高次ほど速く消えるか | Envelope、MSEG、Absorb、Decay、Damp |
| 動きは何Hzで、いつからか | ビブラート、揺らぎ、うねり | LFO、MSEG、Mapper、Mod Noise、Pitch の Vibrato |

使い方は3つある。まず、目標の音を聴いて、4つの質問のどれが一番大きな違いを生んでいるかを分ける。次に、内蔵のオシレータスコープで波形を見て、アタックと減衰の形を確かめる。最後に、モジュールを1つ外して聴き、外した瞬間に失われる性質から、そのモジュールの担当を知る。

### 5. 用語

| 用語 | 一言の説明 |
| --- | --- |
| 部分音 | 音を構成する個々の正弦成分。Additive では部分音が独立して走る |
| 非整数倍音 | 基音の整数倍に並ばない成分。木、金属、ベルの質感を作る |
| Wavetable と Additive | Osc の2つのレンダラー。前者は波形を読み出し、後者は高調波を足し合わせる |
| Unison | 声を重ねて厚みを出す機能。Wavetable では最大16ボイスまで使える |
| TZFM | スルーゼロ FM。FMO の入力タイプで、DX 方式のリニア FM とは別に選ぶ |
| Modal Resonator | 物体の複数のモードを入力に応答させる共鳴体。Profile で物体を選ぶ |
| MSEG | 複数の曲線をモーフできるマルチステージ（Multi-Stage）のエンベロープ。時間単位は16分音符、4分音符、4分音符4つ（Notes）、秒 |
| Absorb | Modal Resonator の各共鳴モードがエネルギーを失う速さ。高いほど減衰が速く、短く暗い音になる |
| Disperse | Modal Resonator の全モードの周波数を広げる（正）か詰める（負）量 |
| Damp | Comb のフィードバック経路にある6dBローパスフィルタの強さ。弦が時間で減衰する様子を模す |
| Profile | Modal Resonator がモデル化する物体の振動応答。共鳴モードの集まりで、A と B を混ぜられる |
| Timeline | 曲線を並べる時間軸。Osc は2〜16本、MSEG は最大8本の曲線が並び、Curve Morph がその上の位置を選ぶ |
| Mapper | 最大128値の変換表。Key、Map Smooth、Map Quantize、Increment の4モードがある |
| Vector | A〜E の5点で4入力の混ぜ方を決める Mix 4in1 のモード。ノートごとに A から E へ動く |
| FX バス | FX Grid の Main と Bus 1–3。Send で Main から他のバスへ信号を送る |

## 具体例・コード

### 最初の1パッチ

1. Init プリセットを開く。
2. メイン格子の空きセルをクリックして Osc 1 を追加し、波形を選んで Volume を下げる。既定の波形でも大きな音が出ることがある、とガイドにある。
3. Filter を追加し、Cutoff を下げる。
4. Lane Mixer の Amp Envelope で Envelope 1 を選び、アタックとリリースを短くする。
5. Filter の Cutoff を右クリックし、Add Modulation から Envelope 1 を選んで深さを調整する。
6. 音を弾いて Cutoff の開き方を聴く。LFO や MSEG を追加すると右のラックに現れる。

### プリセットを逆算する

1. Presets の Showcase から音を選ぶ。
2. メイン格子で使われているモジュールを見る。
3. モジュールをダブルクリックして無効にし、どの音が消えるかを聴く。Solo と Activate All も使える。
4. 残ったモジュールを右クリックして入力レーンを確かめ、パネルで直接モジュレーションと Matrix を確認する。
5. 自分用の Init プリセットに必要なモジュールだけを移し、出発点にする。

## つまずきポイント

- 「Zebra 3 はオシレータ、フィルタ、アンプの順に固定されている」は間違い。レーンの中で順番もルーティングも変えられる。
- 「モジュールが画面にないのは使えないから」は間違い。モジュールは追加したときに、モジュレータは使ったときに画面へ現れる。
- 「音を混ぜるにはミキサーを置かないといけない」は間違い。Osc、Noise、Exciter は上のレーンの信号をそのまま通すので、積むだけで混ざる。
- 「モジュレーション源は LFO とエンベロープだけ」は間違い。Pitch、Gate、Trigger、Mapper、Math も信号として扱える。
- 「フィルタは1種類だけ」は間違い。13モデルがあり、各モデルに最大12の応答がある。
- 「波形は1本の曲線」は間違い。1つのオシレータに最大16本の曲線を持たせ、Timeline 上でモーフできる。さらに Wavetable と Additive の2つのレンダラーから選ぶ。
- 「Zebralette 3 のプリセットはそのまま完全に読める」は間違い。Pan / Volume / Width の直接モジュレーションとエフェクトは外れる。

## 関連ノート

- [[Zebra 3 の音作りレシピ]] — このノートの構成を使った具体的な音作りの例
- [[グラニュラーシンセの仕組み]] — Texture の granular 部分の背景
- [[フィルタの前提知識]] — Filter と Cutoff を扱うための基礎用語
- [[フィルタはなぜフィルタになるのか]] — Filter の13モデルを理解するための土台

## 出典

- u-he, Zebra 3 | u-he, https://u-he.com/products/plug-ins/zebra3/
- u-he, Zebra 3 User Guide Version 3.0.1（2026-07-07）, https://u-he.com/downloads/manuals/plugins/zebra3/Zebra3%20user%20guide.pdf
- u-he, Zebra 3 Release Notes, https://u-he.com/products/synths/zebra3/release-notes/
- u-he, Zebra 3 Releases, https://u-he.com/products/plug-ins/zebra3/releases/
