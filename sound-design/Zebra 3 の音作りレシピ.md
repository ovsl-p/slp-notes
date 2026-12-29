---
title: Zebra 3 の音作りレシピ
aliases: [Zebra 3 の音作りレシピ, Zebra 3 音作りレシピ, Zebra 3 音色レシピ, Zebra3 レシピ]
domain: sound-design
tags: [synth, zebra3, sound-design, synthesis, physical-modeling, fm, recipe]
created: 2026-12-26
updated: 2026-12-30
status: growing
prerequisites: [Zebra 3 の仕組み, 倍音と非整数倍音, エンベロープ]
related: ["[[Zebra 3 の仕組み]]", "[[グラニュラーシンセの仕組み]]", "[[フィルタの前提知識]]"]
sources:
  - u-he, "Zebra 3 | u-he", https://u-he.com/products/plug-ins/zebra3/
  - u-he, "Zebra 3 User Guide" Version 3.0.1 (2026-07-07), https://u-he.com/downloads/manuals/plugins/zebra3/Zebra3%20user%20guide.pdf
  - u-he, "Zebra 3 Release Notes", https://u-he.com/products/synths/zebra3/release-notes/
  - u-he, "Zebra 3 Releases", https://u-he.com/products/plug-ins/zebra3/releases/
---

# Zebra 3 の音作りレシピ

## ひとことで

**音色はオシレータ単体ではなく、音を鳴らし始める部分と、響かせる部分の組で決まる。** Zebra 3 で9つの音を組むときのモジュールの並べ方と、変えたときの音の動きをまとめる。

## 使いどころ

- 音を一から組むとき、どのモジュールから触るかを決める出発点にする。
- プリセットを開いて構造を読むときの対応表にする。鳴りの正体、励起、共鳴体の順に見る。
- 効果音や非現実的な音を設計するとき、どこから手を付けるかを決めるのに使う。
- 数値はすべて目安であり、実機で音を聴きながら合わせる前提で読む。

## 前提となる知識

| 知っておくこと | なぜ必要か |
| --- | --- |
| **励起**と**共鳴体**の分け方 | 励起は音を鳴らし始める部分（Osc、Exciter、Noise）、共鳴体は響きを作る部分（Filter、Comb、Modal Resonator）を指す。各レシピはこの順に組む |
| 非整数倍音 | 基音の整数倍からずれた倍音を指す。ベルや金属音の響きを作る材料になる |
| Exciter、Modal Resonator、Comb | Exciter は短い一撃を出すインパルス発生器、Modal Resonator は木の胴から金属までの共鳴を作るモジュール、Comb は遅延フィードバックで弦や管の共鳴を作るモジュールだ |
| Envelope、MSEG、LFO | Envelope は音の時間変化、MSEG は最大8曲線で描く自由な時間変化、LFO は周期的な揺れを作る。音の動きはここで決まる |
| 音量の扱い | Comb と Modal Resonator は定常信号で非常に大きな音を出す。オシレータの初期波形も大きいことがあるので、Volume を下げてから始める |

モジュールと信号の流れは [[Zebra 3 の仕組み]] にある。Absorb、Disperse、Damp、Profile、Timeline の定義も [[Zebra 3 の仕組み]] の用語表にある。

## 本体の解説

### レシピの型

各レシピは次の4項目で書く。

- 鳴りの正体: その音が何でできているかを1〜2文で書く
- 構成: 信号が流れる順に、右向きの矢印で並べ、役割を添える。音を通さないモジュレータは、動かす対象を添えて書く
- 変えると: 何を動かすとどう変わるかを2〜4項目で書く
- 目安: 設定の方向を示す。実測値ではない

各音色の節は、その音を一言で説明する文から始める。

### 打つ音

#### マリンバ

木の棒をマレットで叩いた、短くて丸い音を作る。

- 鳴りの正体: マレットが当たった数ミリ秒のクリックと、木の棒の非整数倍音の共鳴が重なる。高いモードほど速く減衰する。
- 構成: Exciter（Stiffness は中〜高、Noise は少し、Number は1で1発）→ Modal Resonator（木系の Profile、Position で倍音の強さを調整、Absorb は高め、Disperse は少し、Dry は最小寄り）→ Filter / EQ（高域を整える）→ Amp の Env（Lane Mixer の Amp Envelope、短めに切る）→ Reverb（薄く）
- 変えると:
  - Absorb を下げて Decay を伸ばすと、ベルに近づく
  - Density を下げると、ガラスのような響きに寄る
  - Stiffness を下げると、丸いマレットの音に変わる
  - Number を2〜4にすると、連打が鳴る
- 目安: Absorb は高め、Decay は短め、Density は64くらいかそれ以下、Dry は最小近くから始める。

#### ベル

金属の棒や板を叩いた、長く伸びる響きを作る。

- 鳴りの正体: 非整数倍音と長い減衰が、金属のモードを作る。
- 構成: 次の3案のどれか、または組み合わせを使う。
  - 案1: Exciter（Modal を鳴らす一撃）→ Modal Resonator（Density は高め、Absorb は低めで長く鳴らす、Disperse を上げる）→ Reverb
  - 案2: FMO（TZFM か DX、Ratio は非整数、FM Index は中くらい、Feedback は少し。Ratio は DX の値から1を引いた値）→ Reverb
  - 案3: Osc（Additive の Curve Spectrum で部分音を作るか、Spectral Distortion の Harmonic Clusters / Log Clusters を使う）→ オシレータ FX（Spectral Decay を足す）→ Reverb。ガイドは Log Clusters がベルやオルガンに向くと書いている
- 変えると:
  - Feedback を上げると、金属的な響きが増す
  - Ratio を変えると、基音と部分音の関係が変わる
  - Absorb を下げると、長く鳴る
  - Log Clusters の段数を変えると、オクターブの並びが変わる
- 目安: Absorb は低め、Decay は長め寄りにし、基音は残す。

#### キック

低い正弦波が一瞬で下がり、アタックにクリックが乗る低音を作る。

- 鳴りの正体: 短いピッチ降下の正弦に、アタックのクリックと歪みが乗る。
- 構成: Osc（sine、Additive で Harmonics は16くらい）→ Exciter か Noise の Single Hit（クリックを少量足す）→ Filter（LP）→ Distortion（Soft Clip、Mix は控えめ）→ Amp の Env（短く切る）。ピッチは Pitch の MSEG で下げる
- 変えると:
  - ピッチの落ち方を速くすると「パン」、遅くすると「ドン」と鳴る
  - クリックを増やすと、アタックが立つ
  - Distortion を増やすと、音が太くなる
- 目安: ピッチの落ち幅は1〜2オクターブくらい、時間は数十ミリ秒くらいから試す。クリックはごく少量にとどめる。

### 弾く音

#### プラック（ギター・ハープ）

ギターやハープのように、弦をはじいた直後の倍音が短く鳴り残る音を作る。

- 鳴りの正体: 短い励起が遅延フィードバックの中を回り、弦の倍音列が残る。ガイドは Comb がプラックや擦弦の弦、フルート、調律された打楽器に強いと書いている。
- 構成: Exciter（短く硬め）か Noise の Single Hit → Comb（Simple、Tune はノート追従、Damp は中、Feedback は高め、Dry は0）→ Amp の Env（短め）→ Filter / EQ
- 変えると:
  - Feedback を下げると、短く乾いた音に変わる
  - Feedback を負にすると、1オクターブ下のこもった音が鳴る
  - Damp を上げると、早く減衰する
  - Flavour を最大にして Tone をモジュレーションすると、フェイザーのように動く（ガイドの Tip）
- 目安: Feedback は高めから始めて耳で下げ、Dry は0にする。音量を下げてから触る。

### 吹く音

#### トランペット

明るい持続音に、息とビブラートの動きを足した管の音を作る。

- 鳴りの正体: 整数倍の明るい持続音に、アタックでのフィルタの開き、少し下から当たるピッチ、遅れて入るビブラート、息のノイズが重なる。
- 構成: Osc（saw 寄りの spline か Wavetable）→ Filter（Ladder か Cascade、LP、Cutoff を Env か MSEG で開く）→ Noise（White か Pink、HP 気味、Env でアタックに多め）。ピッチは Pitch の Modulation に短い上昇の MSEG を薄く、Vibrato も薄く入れ、Depth は Env か MSEG で遅れて上げる
  - 別案: Comb の Blown（Pitch Offset がオーバーブロー、Resonance が音色）。ガイドはオーバーブローしたフルートやホルンに強いと書いている
- 変えると:
  - Cutoff の開きが速いほど硬く、遅いほど柔らかく鳴る
  - LP を下げると、丸い音に変わる
  - ノイズを増やすと、息の気配が増す
  - ビブラートを深くすると、大げさな揺れが出る
- 目安: Rate は5〜6Hzくらい、Depth は小さめから始める。ピッチの当たりはごく薄くする。

#### フルート

正弦に近い穏やかな音に、息を重ねた管の音を作る。

- 鳴りの正体: 正弦に近い整数倍音に、息のノイズ、アタックの息、弱いビブラートが乗る。
- 構成: Osc（三角から正弦、Additive で少数倍音）→ Filter（LP で丸める）→ Noise（White か Pink、HP 気味、Env でアタックに多め、持続に薄く）→ Reverb。Comb の Blown も使える
- 変えると:
  - 倍音を足すと、硬い音に変わる
  - ノイズを増やすと、息の気配が増す
  - HP を下げると「フー」、上げると「シー」と鳴る
- 目安: ノイズは Env でアタックに寄せ、リバーブは短めにする。

### 環境の音

#### 風

空気の流れを、動きのあるノイズで作る。

- 鳴りの正体: 広帯域のノイズが狭い帯域のフィルタを通り、その中心がゆっくり動く。強さもゆっくり変わる。
- 構成: Noise（White か Pink、Constant、Width は広め）→ Filter（BP、Resonance は低〜中）→ Reverb（LUSH）。LFO（Rate は非常に遅く）と Mod Noise で Cutoff を動かし、MSEG で Amp をゆっくり上げ下げする
- 変えると:
  - Resonance を上げると、笛のような音程が立つ
  - Pink にすると、低く重い音に変わる
  - LFO を速くすると、吹雪のような音に近づく
  - Noise を2本にして別々の Filter を通すと、「ゴォ」と「ヒュー」を重ねられる
- 目安: LFO は0.05〜0.3Hzくらいから始め、Resonance は上げすぎない。

#### 水

水滴の粒と、細かい粒の集まりである流れを作る。

- 鳴りの正体: 水滴は、短い音程のある粒が不規則に並ぶ。流れは細かい粒が集まる。
- 構成:
  - 滴: Osc（sine）→ Amp の Env（短く）→ Comb（Simple、短め）か Modal Resonator（共鳴を付ける）→ Reverb。ピッチは Pitch の MSEG で上向きに短く動かす
  - 流れ: Noise（Pink）→ Filter（BP）。LFO で Cutoff をゆっくり動かし、Mapper の Increment で粒のタイミングを散らす。粒を連続させるときは MSEG のループを使う
- 変えると:
  - 粒を長くすると、「ピチャ」から「ポチャ」に変わる
  - ピッチの動きを強くすると、「ポコン」と鳴る
  - Comb か Modal を足すと、空間が付く
  - 間隔を散らすと、自然な不規則さが出る
- 目安: 粒は数十ミリ秒くらいにし、ピッチは上向きに動かす。

### 存在しない音

#### sci-fi

現実の楽器にない響きを、非整数倍音と時間で動くスペクトルで作る。

- 鳴りの正体: 非整数倍音と、時間で動くスペクトルと、現実にない共鳴が重なる。
- 構成: 3つの入口から選び、動きと仕上げを足す。
  - 入口1: Osc（Additive の Curve Spectrum、Spectral Distortion の Chaos Patterns / Wild Randomness / Harmonic Clusters / Log Clusters を上げる、Harmonics は256くらい）→ オシレータ FX（Spectral Decay など）→ Curve Morph（Env か LFO か MSEG で動かす）
  - 入口2: FMO（Input は TZFM、Ratio は非整数、Feedback を足す）→ MSEG（FM Index を動かす）
  - 入口3: Noise か Exciter → Comb の Dissonant（金属的）か Modal Resonator（Absorb は低めで長く）→ Ring Modulator か Wavefolder
  - 動き: 4in1 の Vector で4音源を XY で混ぜ、Loop Mode で A から E へ繰り返し動かす。4in4 の Scan でもよい。LFO、Mod Noise、Mapper で常に動かす
  - 仕上げ: Texture（Freeze で音を止め、粒を散らす）→ Reverb（LUSH）→ 8-Tap Delay
  - 例: 未知のドローンは Additive 2本と Noise を Vector で混ぜ、Texture で Freeze し、LUSH Reverb を足す。通信音は FMO の TZFM を高い Ratio で使い、8-Tap Delay と Reverb を足す
- 変えると:
  - Spectral Distortion を上げるほど、非整数倍音が増える
  - Vector の Loop を短くすると、うねりが速くなる
  - Freeze を使うと、音が静止する
  - Ring Modulator を足すと、金属感が出る
- 目安: 原音（Dry）は0にし、モジュールは4〜5個に絞る。

## 具体例・コード

### 早見表

| 音 | 励起 | 共鳴・本体 | 時間と動き | 仕上げ |
| --- | --- | --- | --- | --- |
| マリンバ | Exciter（硬め、1発） | Modal Resonator（木系、Absorb 高め） | Amp の Env 短め | EQ、薄い Reverb |
| ベル | Exciter か FMO | Modal / FMO / Additive（非整数） | Amp の Env 長め、Absorb 低め | Reverb |
| キック | Osc（sine）、ピッチ降下、クリック | Filter、Distortion | Amp の Env 短く、MSEG でピッチ降下 | — |
| プラック | Exciter か Noise 1発 | Comb（Simple、Feedback 高め） | Amp の Env 短め | EQ |
| トランペット | Osc（saw）、息の Noise | Filter（開き）、Comb Blown も可 | Env、MSEG（ピッチとビブラート） | 薄い Reverb |
| フルート | Osc（正弦寄り）、息の Noise | Filter（LP） | Env、薄いビブラート | Reverb |
| 風 | Noise（White / Pink） | Filter（BP） | LFO と Mod Noise で Cutoff | LUSH Reverb |
| 水 | 短い sine / Noise | Comb か Modal、BP Filter | MSEG のピッチ、Mapper で散らす | Reverb |
| sci-fi | Additive か TZFM か Noise | Comb Dissonant か Modal、Vector | Spectral 変化、LFO、MSEG | Texture、8-Tap Delay、LUSH Reverb |

### 作る順番

1. 音の正体を4つの質問（音程と倍音、アタック、減衰、動き）でメモする。
2. 励起を決める（Osc、Exciter、Noise）。
3. 共鳴体を決める（Filter、Comb、Modal Resonator）。
4. 時間と動きを足す（Envelope、MSEG、LFO、Pitch、Mapper）。
5. 最後に FX を足す（EQ、Reverb、Texture）。
6. モジュールを1つ足すたびに、無効にして聴く。

## つまずきポイント

- 「音色はオシレータで決まる」は間違い。打楽器や管は、励起と共鳴体のほうが音色を決める。
- 「レシピの数値どおりに合わせれば同じ音になる」は間違い。数値は方向の目安で、音域やベロシティで変わる。
- 「Modal Resonator や Comb に長い音を入れてよい」は間違い。定常信号では非常に大きな音が出る（ガイドの警告）。励起は短くする。
- 「風はノイズを流すだけで作れる」は間違い。フィルタの中心が動かないと砂嵐のように聞こえる。
- 「水はノイズだけで作れる」は間違い。短い音程のある粒が水滴らしさを作る。
- 「sci-fi は倍音を足せばよい」は間違い。非整数倍音と時間変化の両方が要る。
- 「モジュールは多いほど良い」は間違い。少ないほうが音を整えやすく、後から読み返しやすい（ガイドの Less is More）。

## 関連ノート

- [[Zebra 3 の仕組み]] — モジュールと信号の流れの全体像
- [[グラニュラーシンセの仕組み]] — sci-fi の仕上げで使う Texture の粒の考え方
- [[フィルタの前提知識]] — 風やトランペットで使う LP と BP の基礎

## 出典

- u-he, Zebra 3 | u-he, https://u-he.com/products/plug-ins/zebra3/
- u-he, Zebra 3 User Guide Version 3.0.1, https://u-he.com/downloads/manuals/plugins/zebra3/Zebra3%20user%20guide.pdf
- u-he, Zebra 3 Release Notes, https://u-he.com/products/synths/zebra3/release-notes/
- u-he, Zebra 3 Releases, https://u-he.com/products/plug-ins/zebra3/releases/
