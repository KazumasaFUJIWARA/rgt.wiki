---
updated: 2024-12-19
---

# 概要

Typstは、現代的な組版システムで、LaTeXの代替として注目されています。シンプルな構文、高速なコンパイル、美しい出力が特徴です。

# Typstのインストール方法（和訳）

Typstは複数のパッケージマネージャーを通じてインストールできます。ただし、パッケージマネージャー内のバージョンは最新リリースより遅れている場合があります。

[GitHub: Typst](https://github.com/typst/typst)
の該当部分をChatGPTに自動翻訳させたものが以下:

## 🐧 Linux

* [RepologyでTypstを確認](https://repology.org/project/typst/versions)
* [Snap版Typstを確認](https://snapcraft.io/typst)

---

## 🍎 macOS

```bash
brew install typst
```

---

## 🪟 Windows

```bash
winget install --id Typst.Typst
```

---

## 🦀 Rustツールチェーンを使用する場合

* **最新のリリース版をインストール：**

```bash
cargo install --locked typst-cli
```

* **開発版をインストール：**

```bash
cargo install --git https://github.com/typst/typst --locked typst-cli
```

---

## ❄️ Nixユーザーの場合

* **typstパッケージを使用：**

```bash
nix-shell -p typst
```

* **開発版をビルド・実行：**

```bash
nix run github:typst/typst -- --version
```

---

## 🐳 Dockerユーザーの場合

* **事前ビルド済みイメージを使用：**

```bash
docker run ghcr.io/typst/typst:latest --help
```

# 文章設定ファイルの管理について
Typstのスタイルファイルやテンプレートといった外部ファイルの扱いはTeXとは異なります。
最も簡単な方法は作業しているファイルと同じ場所に設定ファイルを設置する事です。
それ以外の方法は、
[GitHub: Typst/packages](https://github.com/typst/packages)
を確認して下さい。

# リンク
- [Typst公式サイト](https://typst.app/)
- [Typstリファレンス](https://typst.app/docs/reference/)
- [Typstチュートリアル](https://typst.app/docs/tutorial/)
- [Typst GitHub](https://github.com/typst/typst) 