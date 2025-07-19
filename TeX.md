---
updated: 2024-12-19
---

# TeX の導入

## 概要

TeXは、高品質な数式や文書の組版を行うためのシステムです。特に数学や科学技術文書の作成に適しています。

## インストール方法

### Windows

#### TeX Live
1. [TeX Live公式サイト](https://www.tug.org/texlive/)からインストーラーをダウンロード
2. インストーラーを実行（管理者権限が必要）
3. フルインストールを推奨（約4GB）
4. インストール完了後、環境変数PATHに追加

#### MiKTeX
1. [MiKTeX公式サイト](https://miktex.org/)からインストーラーをダウンロード
2. インストーラーを実行
3. 必要に応じてパッケージを自動インストール

### macOS

#### MacTeX
```bash
# Homebrewを使用
brew install --cask mactex

# または公式インストーラーを使用
# https://www.tug.org/mactex/ からダウンロード
```

### Linux

#### TeX Live
```bash
# Ubuntu/Debian
sudo apt-get install texlive-full

# CentOS/RHEL
sudo yum install texlive-scheme-full

# Arch Linux
sudo pacman -S texlive-most
```

## エディタの設定

### VS Code / Cursor
1. **LaTeX Workshop**拡張機能をインストール
2. 設定例：
```json
{
    "latex-workshop.latex.tools": [
        {
            "name": "latexmk",
            "command": "latexmk",
            "args": [
                "-pdf",
                "-interaction=nonstopmode",
                "-synctex=1",
                "%DOC%"
            ]
        }
    ],
    "latex-workshop.latex.recipes": [
        {
            "name": "latexmk",
            "tools": [
                "latexmk"
            ]
        }
    ],
    "latex-workshop.view.pdf.viewer": "tab"
}
```

### TeXstudio
1. [TeXstudio公式サイト](https://www.texstudio.org/)からダウンロード
2. インストール後、設定でTeXのパスを確認

## 基本的な使用方法

### 最小限のLaTeX文書
```latex
\documentclass{article}
\usepackage[utf8]{inputenc}
\usepackage{amsmath}

\title{タイトル}
\author{著者名}
\date{\today}

\begin{document}

\maketitle

\section{はじめに}

これは基本的なLaTeX文書です。

\section{数式の例}

インライン数式: $E = mc^2$

ディスプレイ数式:
\begin{equation}
    \int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
\end{equation}

\end{document}
```

### コンパイル方法
```bash
# PDFを生成
pdflatex document.tex

# または latexmk を使用
latexmk -pdf document.tex
```

## よく使うパッケージ

### 日本語対応
```latex
\usepackage[utf8]{inputenc}
\usepackage{CJKutf8}
\usepackage{luatexja}  % LuaLaTeX使用時
```

### 数式
```latex
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{mathtools}
```

### 図表
```latex
\usepackage{graphicx}
\usepackage{float}
\usepackage{booktabs}
```

## トラブルシューティング

### よくある問題

1. **文字化け**
   - エンコーディングをUTF-8に設定
   - 日本語フォントの確認

2. **パッケージが見つからない**
   - TeX Live Managerでパッケージをインストール
   - MiKTeX Consoleでパッケージを追加

3. **コンパイルエラー**
   - ログファイル（.log）を確認
   - 構文エラーの修正

## 参考資料

- [TeX Users Group](https://www.tug.org/)
- [LaTeX2e リファレンスマニュアル](https://www.latex-project.org/help/documentation/)
- [TeX Wiki](https://texwiki.texjp.org/) 