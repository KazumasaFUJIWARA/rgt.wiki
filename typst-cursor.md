# 概要

このドキュメントは、CursorでTypstを使用するための設定方法をまとめています。

# 前提
- typstがinstallされている
	- Windowsの場合は, wslでなくwindows側に 
- Cursorがinstallされている

# 拡張機能
- 拡張機能**Tinymist Typst**をinstall
	- 念の為, 再起動
	- `typ`を起動すると、ファイルの上部でpreviewを選択できるようになる.

# スニペット設定
## `typst.json`を設置
1. `Ctrl-Shift-p`で`Snippets:Configuration Snippet`を選択
1. `typst`を選択
1. スニペットファイル [snippet/typst.json](snippet/typst.json)を貼り付け

## 使用方法
例えば`;alpha`と入力すると,
変換候補が出てくるので,
対応する候補を選択

*** 補足
- `;`の利用は, 他のhoverとの競合を避ける為に利用しています.
- `,<`と`.>`は`;<=>`などと競合を避ける為に利用しています.
	- `〈x〉`はJapanese Blacketと巷で呼ばれていて,　よく利用する記号です.

## 主要なスニペット
[対応表](snippet.md)を参照

# コンパイルエラー
- Typstがインストールされているか確認
- パスが正しく設定されているか確認 