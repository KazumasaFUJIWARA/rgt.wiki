---
updated: 2024-12-19
---

# Typst の導入

## 概要

Typstは、現代的な組版システムで、LaTeXの代替として注目されています。シンプルな構文、高速なコンパイル、美しい出力が特徴です。

## インストール方法

### Windows

#### 公式インストーラー
1. [Typst公式サイト](https://typst.app/)からインストーラーをダウンロード
2. インストーラーを実行
3. 環境変数PATHに自動追加

#### Chocolatey
```powershell
choco install typst
```

#### Scoop
```powershell
scoop install typst
```

### macOS

#### Homebrew
```bash
brew install typst
```

#### 公式インストーラー
1. [Typst公式サイト](https://typst.app/)からmacOS用インストーラーをダウンロード
2. インストーラーを実行

### Linux

#### 公式バイナリ
```bash
# 最新版をダウンロード
curl -L https://github.com/typst/typst/releases/latest/download/typst-linux-x86_64.tar.gz | tar xz

# バイナリをパスに追加
sudo mv typst /usr/local/bin/
```

#### パッケージマネージャー
```bash
# Arch Linux
sudo pacman -S typst

# Nix
nix-env -iA nixpkgs.typst
```

## エディタの設定

### VS Code / Cursor
1. **Typst**拡張機能をインストール
2. 設定例：
```json
{
    "typst-lsp.serverPath": "typst",
    "typst-lsp.exportPdf": "onSave",
    "typst-lsp.exportPdfPath": "pdf"
}
```

### Neovim
```lua
-- プラグイン設定例
require('typst').setup({
    cmd = { "typst-lsp" },
    filetypes = { "typst" },
})
```

## 基本的な使用方法

### 最小限のTypst文書
```typst
#set page(
  paper: "a4",
  margin: (x: 2.5cm, y: 2.5cm)
)

#set text(font: "Noto Sans CJK JP")

= タイトル
#v(1em)

これは基本的なTypst文書です。

== 数式の例

インライン数式: $E = mc^2$

ディスプレイ数式:
$ int_(-oo)^(oo) e^(-x^2) dx = sqrt(pi) $

== リストの例

- 項目1
- 項目2
  - サブ項目2.1
  - サブ項目2.2
- 項目3

== 表の例

#table(
  columns: 3,
  [*名前*], [*年齢*], [*職業*],
  [田中], [25], [エンジニア],
  [佐藤], [30], [デザイナー],
)
```

### コンパイル方法
```bash
# PDFを生成
typst compile document.typ

# フォントキャッシュをクリア
typst fonts

# バージョン確認
typst --version
```

## 主要な機能

### 数式
```typst
# 基本的な数式
$ a + b = c $

# 複雑な数式
$ sum_(i=1)^n i = (n(n+1))/2 $

# 行列
$ mat(1, 2; 3, 4) $

# 分数
$ 1/2 + 1/3 = 5/6 $
```

### 図形とグラフィックス
```typst
# 円
#circle(radius: 1cm, fill: blue)

# 矩形
#rect(width: 2cm, height: 1cm, fill: red)

# 線
#line(start: (0, 0), end: (2cm, 1cm))

# 画像
#image("path/to/image.png", width: 50%)
```

### ページレイアウト
```typst
#set page(
  paper: "a4",
  margin: (x: 2cm, y: 2cm),
  header: align(right)[ページ #counter(page)],
  footer: align(center)[文書タイトル]
)
```

## 日本語対応

### フォント設定
```typst
#set text(font: "Noto Sans CJK JP")

# または複数フォントを指定
#set text(font: ("Noto Sans CJK JP", "Times New Roman"))
```

### 縦書き対応
```typst
#set page(
  paper: "a4",
  margin: (x: 2cm, y: 2cm),
  text-direction: "ttb"  # 縦書き
)
```

## パッケージとテンプレート

### テンプレートの使用
```typst
#import "template.typ": *

#show: template.with(
  title: "文書タイトル",
  author: "著者名"
)

文書の内容...
```

### カスタム関数
```typst
#let note(body) = {
  box(
    fill: rgb(0.9, 0.9, 1),
    inset: 1em,
    radius: 4pt,
    [*注意:* #body]
  )
}

#note[これは注意書きです。]
```

## トラブルシューティング

### よくある問題

1. **フォントが見つからない**
   ```bash
   typst fonts  # フォントキャッシュを更新
   ```

2. **コンパイルエラー**
   - エラーメッセージを確認
   - 構文エラーの修正

3. **日本語が表示されない**
   - 日本語フォントのインストール
   - フォント設定の確認

## 参考資料

- [Typst公式サイト](https://typst.app/)
- [Typstリファレンス](https://typst.app/docs/reference/)
- [Typstチュートリアル](https://typst.app/docs/tutorial/)
- [Typst GitHub](https://github.com/typst/typst) 