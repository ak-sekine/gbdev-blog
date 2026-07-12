---
layout: post
title: "Pocket Sweeper開発 - 仕様を整理してVersion 2サウンドを検証する"
date: 2026-07-12 23:00:00 +0900
categories: [gameboy-dev]
tags: [gameboy, rgbds, pocket-sweeper, audio, json, huge-tracker, sameboy, codex]
---

## はじめに

ゲームボーイ向けマインスイーパー `Pocket Sweeper` 開発の続きです。

今回は、実装を進める前に仕様の置き場所を整理するところから始めました。`PROJECT.md` にサウンドやJSONの詳細が増え、プロジェクト全体の入口としては大きくなっていたためです。さらに、4チャンネルのBGMを扱うVersion 2のサウンド仕様も、Pulse、Wave、Noiseまで含めると一つの文書だけでは管理しづらくなっていました。

そこで、7月11日から12日にかけて、次の順番で作業しました。

- `PROJECT.md` を整理し、詳細仕様を `docs/` へ分割する
- Version 2のJSON変換を実装する
- 比較用JSONを用意する
- hUGETrackerのExport ASMとJSONから直接生成したASMを比較する
- 比較用のサウンドテストROMをSameBoyで再生する

今回は、仕様整理、実装、検証を一つの流れとしてまとめます。

## PROJECT.mdを整理する

最初に、`PROJECT.md` の役割を整理しました。今後は、プロジェクト全体の入口、全体方針、要約、WBSの正本として扱います。一方、詳細仕様は分野別の仕様書を正本にします。

詳細仕様として、次のファイルを `docs/` に置きました。

- `docs/json-format.md`: 楽曲定義JSONの仕様
- `docs/sound-spec.md`: サウンドの仕様
- `docs/system-design.md`: システム構成と設計
- `docs/graphics-spec.md`: 画像・描画の仕様
- `docs/game-spec.md`: ゲーム仕様

サウンド詳細を `PROJECT.md` から分野別仕様書へ集約し、`PROJECT.md` では仕様書へのリンクとWBSを管理する形にしました。WBSについては、Version 2対応の進捗も `PROJECT.md` に残し、詳細なルールやデータ形式は各仕様書に置きます。

これは単に `PROJECT.md` を小さくしただけではありません。仕様の責務を整理し、同じ詳細仕様を複数の場所に重複して書かないための変更です。たとえばJSONの項目を確認したいときは `docs/json-format.md`、サウンドの設計を確認したいときは `docs/sound-spec.md` を参照します。

入口と詳細仕様を分けたことで、AIを使って作業するときも、必要な分野の仕様だけを参照しやすくなりました。全体のWBSを確認するときは `PROJECT.md`、実装条件を確認するときは関係する `docs/` という使い分けができます。

## Version 2サウンド対応

仕様の置き場所を整理した後、JSON変換ツールのVersion 2対応を進めました。Version 2では、`pulse1`、`pulse2`、`wave`、`noise` の4チャンネルをJSONで扱います。変換先は、hUGETrackerで読み込めるUGEと、hUGEDriver用のRGBDS ASMです。

### Pulse Instrument

Pulseについては、Pulse共通のInstrument項目を扱えるようにしました。CH1 / Pulse1では周波数スイープの項目を扱い、CH2 / Pulse2では `length` と `length_enable` を扱います。また、CH2でCH1専用のSweep項目を指定することはエラーにします。Version 1の入力との互換性も変換ツール側で維持しています。

### Wave InstrumentとWave table

CH3 / Waveでは、Wave Instrumentの `length`、`length_enable`、`output_level`、Wave table参照を扱えるようにしました。Wave tableは名前を内部の番号へ解決し、32個の4bitサンプルを16byteへパックします。UGE出力では最大16 bankへ補完し、直接生成ASMでは同じWaveデータを出力します。

### Noise Instrument

CH4 / Noiseでは、Version 2のNoise Instrumentを追加しました。`length`、`length_enable`、`initial_volume`、エンベロープ関連項目に加えて、`width_mode` の `15bit` と `7bit` を扱います。未知の項目を受け入れない検証も追加しました。

### Noise noteとNR43

Noiseのnoteは、通常の音程をそのまま鳴らすものではありません。CH4のnote文字列を内部のnote番号へ変換し、note番号からNR43のclock shiftとdivisor codeに相当する値を生成します。

そのうえで、Instrumentの `width_mode` とnote由来の値を合成します。同じNoise Instrumentでも異なるnoteを使えるようになり、同じnoteでも `15bit` と `7bit` の違いをInstrument側から反映できる形になりました。

### length、rest、再trigger

noteの `length` はpatternのrow数へ展開します。音符の後ろには空行を追加しますが、その空行では再triggerしません。一方、同じnoteを次のイベントとしてもう一度記述した場合は、その位置で再triggerします。`rest` は音符のない行として扱います。

この動作は、同じnoteを複数回使うNoiseパターンと、`length` の展開を含むテストで確認しました。

## 比較用JSONを作る

実装結果を比較しやすくするため、`assets/bgm_v2_asm_compare.json` を作成しました。これはVersion 2の機能を一つの短いデータにまとめた比較用の入力です。

比較用JSONには、次の要素を入れています。

- CH1〜CH4の4チャンネル
- Pulse Instrument
- Wave Instrument
- Noise Instrument
- 32サンプルのWave table
- `width_mode` の `15bit` と `7bit`
- Noise note
- noteの `length`
- `rest`
- 同じnoteを別のイベントとして記述する再trigger

JSON全体を記事へ掲載する代わりに、構造だけ示すと次のようになります。

```json
{
  "version": 2,
  "order": ["compare"],
  "patterns": { "compare": { "channels": { "noise": [] } } }
}
```

実際のファイルでは、Pulse、Wave、NoiseそれぞれのInstrumentと4チャンネル分のnote列を定義しています。この一つの入力から、UGEと直接生成ASMの両方を作ります。

## hUGETrackerとの比較

今回の中心は、hUGETrackerのExport ASMと、JSONから直接生成したASMの比較です。

流れは次のとおりです。

1. `assets/bgm_v2_asm_compare.json` からUGEを生成する
2. 生成したUGEをhUGETrackerで読み込む
3. hUGETrackerからASMをExportする
4. 同じJSONから `tools/json_to_huge_asm.py` で直接ASMを生成する
5. 2つのASMを比較する

UGEの生成には `tools/json_to_uge.py` を使いました。

```bash
python3 tools/json_to_uge.py assets/bgm_v2_asm_compare.json obj/bgm_v2_asm_compare.uge
```

直接生成ASMは次のように作成します。

```bash
python3 tools/json_to_huge_asm.py assets/bgm_v2_asm_compare.json obj/bgm_v2_asm_compare.asm
```

比較したのは、文字列としての完全一致ではなく、hUGEDriverが再生するデータとして同じ意味を持っているかです。確認できた主な一致項目は次のとおりです。

- tempo
- Pattern
- Order
- Instrument
- Wave table
- NoiseのnoteとInstrument
- noteの `length` 展開
- `rest`
- 再triggerの位置

Noiseについては、同じInstrumentで異なるnoteを使った場合のnoteデータ、同じnoteで `width_mode` を変えた場合のInstrumentデータを確認しました。`length` 展開後の空行が再triggerせず、同じnoteを次のイベントとして記述した位置では再trigger候補になることも、UGE側とASM側で確認しています。

一方、表現が異なる部分もあります。ラベル名やコメントは生成元によって異なります。また、空のデータを表す箇所では `ds 2` と `dw 0` のように記述方法が異なる場合があります。Wave tableも、Export側と直接生成側で出力方法は同じ文字列になるとは限りません。

これらはテキスト表現の違いです。今回の結果は「ASMが完全一致した」ということではなく、tempo、Pattern、Order、Instrument、Wave table、Noise、行展開、再triggerといった再生に必要な意味上のデータが同じになった、という確認です。

## SameBoyで確認する

最後に、比較用の直接生成ASMからサウンドテストROMを作成しました。`tools/build_sound_test_rom.py` は、指定したhUGEDriver用ASMをincludeする最小ROMを生成し、hUGEDriverを組み込んで起動時から指定曲を再生します。

```bash
python3 tools/build_sound_test_rom.py obj/bgm_v2_asm_compare.asm build/bgm_v2_asm_compare_sound.gb
```

この確認ではゲーム本体のROMを書き換えず、サウンドだけを確認できるROMを使いました。生成したROMをSameBoyで起動し、Noiseを含むBGMが正常に再生されることを確認しました。再生中に停止したり、暴走したりする問題はありませんでした。

今回確認できたのは、Version 2のNoiseを含むBGMがテストROM上で再生されることです。Noiseの15bitと7bitの違いを聴感だけで完全に確認した、という意味ではありません。まずはJSONからUGE・ASMを経由して、実際のGame Boy ROM上で再生まで到達できることを確認しました。

## 今回の成果

今回は、仕様整理から実装、比較、再生確認までをつなげることができました。

- `PROJECT.md` をプロジェクト全体の入口とWBSの正本として軽量化できた
- 詳細仕様を `docs/` の分野別仕様書へ移し、仕様の責務を整理できた
- AIが全体方針と必要な詳細仕様を分けて参照しやすくなった
- Version 2のPulse、Wave、Wave table、Noise対応が進んだ
- Noise noteからNR43値を生成し、`width_mode` と合成できるようになった
- `length`、`rest`、再triggerの扱いを確認できた
- hUGETracker Export ASMと直接生成ASMで、意味上同じデータが生成されることを確認できた
- SameBoyでNoiseを含むBGMをサウンドテストROMから再生できた

実装だけを先に進めるのではなく、正本となる仕様を整理してから変換ツールを更新し、最後に別経路の生成結果と実際の再生で確認する流れを作れた点が、今回の大きな成果です。

## 次回予定

最新の `PROJECT.md` では、Version 2 CH4 note変換の検証項目として、Version 1の既存Noise / SFX動作に影響がないことの確認が未完了です。次回は、Version 2対応によって既存のNoise効果音やSFXの動作が変わっていないかを確認します。

Version 2 note volumeの出力方式や変換も、引き続き未完了のWBSとして残っています。まずは既存機能への影響範囲を確認し、その後に残っているVersion 2の出力項目へ進む予定です。

## まとめ

今回は、肥大化した `PROJECT.md` を整理し、詳細仕様を `docs/` へ分割しました。そのうえで、Version 2の4チャンネルJSONに対応するPulse、Wave、Wave table、Noise、Noise note変換を実装しました。

比較用JSONを使って、hUGETracker経由のASMとJSONから直接生成したASMを比較した結果、テキストの表現には差があるものの、再生に必要なデータは意味上一致しました。さらに、直接生成ASMからサウンドテストROMを作り、SameBoyでNoiseを含むBGMを再生できることも確認しました。

仕様を整理し、実装し、別の生成経路とエミュレータで検証する。この流れをサウンド開発の基本的な進め方として確認できた作業でした。

