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
## 概要
スニペットは, よく使うコードや定型文を簡単に挿入できる機能です.
特定のキーワードやショートカットを入力することで,
あらかじめ登録しておいたテンプレートを素早く呼び出すことができます.

## `typst.json`を設置
1. `Ctrl-Shift-p`で`Snippets:Configuration Snippet`を選択
1. `typst`を選択
1. スニペットファイルを貼り付け
	- 藤原和将のスニペットファイル群はこちらにあります[cursor-snippet](https://github.com/KazumasaFUJIWARA/cursor-snippet.git)

# コンパイルエラー
- Typstがインストールされているか確認
- パスが正しく設定されているか確認 