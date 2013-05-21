# spring

ばね質点モデルによる 2 次元糸シミュレータのサンプルプログラムです。

## 概要

本プログラムは、ブログ記事「[メディアデザインセミナー１](https://tokoik.github.io/blog/2019/06/03/opengl/)」の後半の課題（糸）として作成された、ばね質点モデルに基づく 2 次元の折れ線（糸）シミュレーションプログラムです。
結び目（質点）の間をばねとダンパで接続し、オイラー法等の数値積分により物理挙動を計算して描画します。

## 対応環境

- **Windows**: Visual Studio 2019 / 2022 (CMake 3.22 以上)
- **macOS**: Xcode (Command Line Tools 含む, CMake 3.22 以上)
- **Linux**: Ubuntu 20.04 / 22.04 LTS (GCC, freeglut3-dev, libgl1-mesa-dev, libglu1-mesa-dev, CMake 3.22 以上)

## ビルド手順

### Windows (Visual Studio)

```powershell
cmake -B build -S .
cmake --build build --config Release
```

Visual Studio でソリューションを開く場合は、`build/spring.sln` を開いてビルドしてください。

### macOS (Xcode / Makefile)

```bash
cmake -B build -S . -G Xcode
cmake --build build --config Release
```

または Makefile 生成:

```bash
cmake -B build -S .
cmake --build build
```

### Linux (Ubuntu)

必要なパッケージをインストールした上でビルドします。

```bash
sudo apt-get install build-essential cmake freeglut3-dev libgl1-mesa-dev libglu1-mesa-dev
cmake -B build -S .
cmake --build build
```

## 起動方法

ビルド完了後、生成された実行ファイルを実行します。

- **Windows**: `build\Release\spring.exe`
- **macOS**: `build/Release/spring.app` または `build/spring`
- **Linux**: `build/spring`

## 操作方法

- **左マウスボタンドラッグ**: 選択した結び目（質点）の移動
- **右マウスボタンクリック**: 選択した結び目の固定 / 解除の切り替え（青: 固定点、赤: 移動点）
- **Q / ESC キー**: プログラムの終了

## プログラムの解説

- `main.cpp`: ウィンドウ生成、GLUT イベントループ、結び目選択・ドラッグ操作、描画ループを管理します。
- `draw.cpp`: シミュレーションのステップ更新および折れ線の描画処理（`polyline` の呼び出し）を行います。
- `gg.cpp` / `gg.h`: OpenGL 補助ライブラリおよびトラックボール・拡張機能のサポートを提供します。
