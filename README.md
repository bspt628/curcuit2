# Butterworth Filter Calculator

> Pythonで実装した任意次数のButterworthフィルタ素子値計算プログラム

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![SymPy](https://img.shields.io/badge/SymPy-required-green.svg)](https://www.sympy.org/)

[English](#english) | [日本語](#japanese)

---

## <a name="english"></a>🇬🇧 English

### Overview

A Python-based calculator that computes component values (inductors and capacitors) for Butterworth filters of any order using SymPy symbolic mathematics.

### Features

- ✅ **4 Filter Types**: LPF, HPF, BPF, BEF
- ✅ **Arbitrary Order**: Any order supported (tested up to 1000th order)
- ✅ **2 Calculation Modes**: Fast (approximate) or Precise (symbolic)
- ✅ **2 Circuit Topologies**: R-∞ type and 0-R type
- ✅ **LaTeX Output**: Export transfer functions and component values

### Quick Start

```bash
# Download the file
git clone https://github.com/bspt628/curcuit2.git
cd curcuit2

# Run the program
python3 butterworth_calc.py
```

### Requirements

- Python 3.x
- SymPy library

```bash
pip install sympy
```

---

## <a name="japanese"></a>🇯🇵 日本語

### 概要

任意の次数のButterworthフィルタの素子値（インダクタとキャパシタ）を計算するPythonプログラムです。SymPyによる記号計算を活用し、厳密解または近似解を求めることができます。

### 主な機能

- ✅ **4種類のフィルタ**: LPF（ローパス）、HPF（ハイパス）、BPF（バンドパス）、BEF（バンドエリミネーション）
- ✅ **任意の次数**: どんな次数でも対応可能（1000次まで動作確認済み）
- ✅ **2つの計算モード**: 高速（近似解）または厳密（記号計算）
- ✅ **2つの回路形式**: R-∞型と0-R型
- ✅ **LaTeX出力**: 伝達関数と素子値をLaTeX形式で出力可能

### クイックスタート

```bash
# リポジトリをクローン
git clone https://github.com/bspt628/curcuit2.git
cd curcuit2

# プログラムを実行
python3 butterworth_calc.py
```

### 必要な環境

- Python 3.x
- SymPy ライブラリ

```bash
pip install sympy
```

---

## 📖 詳細な使用方法

### 1. 計算モードの選択

```
select calc mode:
 1: fast
 2: precise
```

| モード | 説明 | 特徴 |
|--------|------|------|
| **1: Fast** | 近似解を計算 | π ≈ 3.1415926535を使用。どんな次数でも必ず結果が得られる |
| **2: Precise** | 厳密解を計算 | 記号的にπを扱う。次数によってはフリーズする可能性あり（7次など） |

### 2. フィルタタイプの選択

```
select filter mode:
 1: LPF
 2: HPF
 3: BPF
 4: BEF
```

| タイプ | 名称 | 用途 |
|--------|------|------|
| **LPF** | Low-Pass Filter | 低周波数成分を通過させる |
| **HPF** | High-Pass Filter | 高周波数成分を通過させる |
| **BPF** | Band-Pass Filter | 特定の周波数帯域を通過させる |
| **BEF** | Band-Elimination Filter | 特定の周波数帯域を遮断する |

### 3. 回路トポロジーの選択

```
select curcuit mode:
 1: R-inf
 2: 0-R
```

| モード | 入力インピーダンス | 出力インピーダンス | 素子の並び順 |
|--------|-------------------|-------------------|-------------|
| **R-∞型** | R（有限） | ∞（開放） | 入力側から順番 |
| **0-R型** | 0（短絡） | R（有限） | 出力側から順番 |

### 4. 次数の入力

```
enter order:
```

フィルタの次数を正の整数で入力します。次数が高いほど急峻な減衰特性が得られます。

### 5. 周波数・抵抗値の設定

#### LPF・HPFの場合

```
select whether you want to change:
・cutoff frequency
・resistance value
 1: Yes
 2: No
```

- **Yes**: カットオフ周波数と抵抗値を任意に設定
- **No**: 規格化回路（ωc = 1 rad/s, R = 1 Ω）として計算

**Yesを選択した場合:**
```
enter cutoff frequency [Hz]: 1000
enter resistance value [Ω]: 50
```

#### BPF・BEFの場合

```
select whether you want to change:
・cutoff frequency
 1: Yes
 2: No
```

**Yesを選択すると2つの遮断周波数を入力:**
```
enter cutoff1 frequency [Hz]: 800
enter cutoff2 frequency [Hz]: 1200
```

注意: `cutoff1 < cutoff2` である必要があります。

### 6. 表示桁数の設定

```
enter the number of digits for result: 5
```

計算結果の有効桁数を指定します。

---

## 📊 出力結果の読み方

### LPF・HPFの場合

**例: 4次 R-∞型 規格化LPF**

```
---- result ----
First element is INDUCTOR

element 1: 3.82683e-1 [H]
element 2: 1.08239e+0 [F]
element 3: 1.57716e+0 [H]
element 4: 1.53073e+0 [F]
```

#### 解釈方法

1. **素子の並び順**: 設計した抵抗に近い側から順番
   - R-∞型: 入力側から
   - 0-R型: 出力側から

2. **素子の種類**:
   - 最初の素子の種類が明記される
   - 以降はインダクタとキャパシタが交互に配置

3. **回路への配置**:
   - **LPF**: インダクタは直列、キャパシタは並列
   - **HPF**: インダクタは並列、キャパシタは直列

### BPF・BEFの場合

**例: 3次 0-R型 BPF**

```
---- result ----
elements group 1 is placed in series
  inductor:  8.84194e-3 [H]
  capacitor: 2.86479e-1 [F]
elements group 2 is placed in parallel
  inductor:  1.07430e-1 [H]
  capacitor: 2.35785e-2 [F]
elements group 3 is placed in series
  inductor:  2.65258e-2 [H]
  capacitor: 9.54930e-2 [F]
```

#### 解釈方法

1. **素子群の構成**: 各グループはLCペアで構成
   - `series`: インダクタとキャパシタを直列接続
   - `parallel`: インダクタとキャパシタを並列接続

2. **回路への配置**: LPFの対応素子により決定

| LPF の素子 | BPF での配置 | BEF での配置 |
|-----------|-------------|-------------|
| インダクタ | 回路に直列 | 回路に並列 |
| キャパシタ | 回路に並列 | 回路に直列 |

---

## 📐 LaTeX出力機能

プログラム実行後、LaTeX形式での出力を選択できます。

```
Need latex output?:
 1: Yes
 2: No
```

**出力例（4次 R-∞型 規格化LPF）:**

```latex
Transfer function

$$ n = 4,  F(s) = \frac{1}{s^{4} + s^{3} \left(\sqrt{2 - \sqrt{2}} + \sqrt{\sqrt{2} + 2}\right) + s^{2} \left(\sqrt{2} + 2\right) + s \left(\sqrt{2 - \sqrt{2}} + \sqrt{\sqrt{2} + 2}\right) + 1} $$

Approximate solution

$$ F(s) = \frac{1}{s^{4} + 2.6131 s^{3} + 3.4142 s^{2} + 2.6131 s + 1.0} $$

the value of elements

First element is INDUCTOR

$$ element 1: \frac{1}{\sqrt{2 - \sqrt{2}} + \sqrt{\sqrt{2} + 2}} (\simeq 0.38268)\,\mathrm{[H]} $$

$$ element 2: - \sqrt{\sqrt{2} + 2} - \sqrt{2 - \sqrt{2}} + \sqrt{2} \sqrt{2 - \sqrt{2}} + \sqrt{2} \sqrt{\sqrt{2} + 2} (\simeq 1.0824)\,\mathrm{[F]} $$

$$ element 3: \frac{2 + \frac{3 \sqrt{2}}{2}}{\sqrt{2 - \sqrt{2}} + \sqrt{\sqrt{2} + 2}} (\simeq 1.5772)\,\mathrm{[H]} $$

$$ element 4: - \sqrt{2} \sqrt{\sqrt{2} + 2} - \sqrt{2} \sqrt{2 - \sqrt{2}} + 2 \sqrt{2 - \sqrt{2}} + 2 \sqrt{\sqrt{2} + 2} (\simeq 1.5307)\,\mathrm{[F]} $$
```

---

## 🧮 技術的背景

### Butterworthフィルタの特性

- **最大平坦特性**: 通過帯域で最も平坦な周波数応答
- **リップルなし**: 通過帯域と阻止帯域にリップルがない
- **カットオフ特性**: カットオフ周波数で-3dB
- **減衰特性**: -20n dB/decade（n = フィルタ次数）

### アルゴリズム

1. **伝達関数の導出**
   - Butterworth多項式の極を計算
   - s平面の左半面の極のみを使用（安定性のため）

2. **連分数展開**
   - 伝達関数を偶数次と奇数次に分離
   - 連分数展開により素子値を抽出

3. **周波数変換**
   - LPF正規化回路から目的の周波数特性へ変換
   - HPF, BPF, BEFは周波数変換により実現

---

## ⚠️ 既知の問題

- 厳密計算モードで特定の次数（7次など）でフリーズする可能性
- 極端な周波数や次数では実用的でない素子値が計算される場合がある

---

## 📝 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

---

## 🤝 貢献

バグ報告や機能提案は、GitHubのIssuesでお願いします。

---

## 📚 参考文献

- Butterworth, S. (1930). "On the Theory of Filter Amplifiers". Wireless Engineer, vol. 7, pp. 536-541.
- 松澤昭『電子回路』（森北出版）
- 佐藤太一『フィルタ回路の設計』（CQ出版社）

---

**開発者**: bspt628
**リポジトリ**: https://github.com/bspt628/curcuit2
