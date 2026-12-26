# QBStrum

[English](README.md) | **日本語**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](Resources/license.txt)
[![VST3](https://img.shields.io/badge/VST3-Steinberg-blueviolet)](https://www.steinberg.net/developers/)
[![Windows](https://img.shields.io/badge/OS-Windows-blue)](#)

Studio One（Fender Studio Pro）で使用する  
ギター用ストラム／コード演奏支援 VST3 プラグインです

![QBStrum UI](docs/image/QBStrum_Main_1.png)

---

## 概要

QBStrum は、  
**コード指定 + ストラム／ブラッシング操作**を  
MIDI レベルで制御するギター演奏支援プラグインです。

コード、ボイシング、ストラム方向、ブラシ、ミュート、  
アルペジオ、アーティキュレーションなどを  
**KeySwitch とパラメータ操作**で統合的に扱えます。

※ 本プラグインは **MIDI 処理専用**であり、  
オーディオ信号は生成しません。別途ギター音源が必要です。

---

## 対応環境

- OS: **Windows**
- DAW: **VST3 対応 DAW**
  - 動作確認：Studio One 7 / Fender Studio Pro 8  
- ギター音源（別途必要）  
  - MIDI 入力対応音源（例：Ample Guitar）

---

## ダウンロード・インストール

### 手順

1. このページ右側の **Releases** から最新版をダウンロードします。  

2. ダウンロードした zip を任意の場所に展開します。  

3. 展開されたフォルダ内の **QBStrum.vst3** を  
   フォルダごと VST3 プラグインフォルダへ配置します。

#### VST3 フォルダ例

C:\Program Files\Common Files\VST3

---

## 付属プリセットファイル

zip ファイルには `presets` フォルダ内に  
以下のファイルが含まれています。

| ファイル | 説明 |
|------|-------------|
| `default.qbs` | 既定のコードマップ（JSON形式） |
| `QBStrum.pitchlist` | ピッチ名定義（ノート／ドラムマップ表示） |
| `QBStrum.keyswitch` | コード制御用KeySwitch定義 |

---

## プリセットファイルの役割と配置先

### `default.qbs`
- 初回起動時に自動ロードされるコードマップ  
- ユーザー編集・差し替え可能  

**配置先**
%USERPROFILE%\Documents\VST3 Presets\MinMax\QBStrum\ChordPreset

※ `%USERPROFILE%` はユーザーごとに異なります  
（例：`C:\Users\YourName`）

---

### `QBStrum.keyswitch`
- コード指定・切り替え用 KeySwitch 定義  
- Studio One 用

**配置先**
Studio One ユーザープリセットフォルダ  
`Key Switches`

---

### `QBStrum.pitchlist`
- DAW 側のノート名／ドラムマップ表示用  
- Studio One 用

**配置先**
Studio One ユーザープリセットフォルダ  
`Pitch Names`

---

## 注意事項

- QBStrum は **Studio One / Fender Studio Pro** での使用を前提に設計されています。  
- 他 DAW でも動作する可能性はありますが、  
  付属リソースは正しく認識されない場合があります。

---

## 免責事項

本ソフトウェアは無償で提供されます。  
本ソフトウェアの使用または使用不能から生じる  
いかなる損害についても、作者は一切の責任を負いません。  
本ソフトウェアは予告なく提供を中止することがあります。

---
## ドキュメント
[![GitHub Pages](https://img.shields.io/badge/GitHub-Pages-blue)](https://MinMax25.github.io/QBStrum/)
---

## 📄 ライセンス

MIT License
