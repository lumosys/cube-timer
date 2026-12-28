# キューブタイマー

Copyright (C) 2026 Cube Timer contributors

この配布物のプログラムは GNU General Public License バージョン3またはそれ以降（GPL-3.0-or-later）の条件で利用、改変、再配布できます。法令で認められる範囲で無保証です。ライセンス全文は [LICENSE](LICENSE) に収録しています。

## 実行と編集

[index.html](index.html) がアプリ本体で、編集用ソースを兼ねています。ブラウザで開くか、静的なウェブサイトにそのまま配置してください。ビルドやパッケージのインストールは不要です。HTML内にCSS、JavaScript、アイコン、スクランブル生成用のWorkerを収録しています。画面上部の「GPL」からライセンス表示とソース保存を利用できます。

操作ガイドは [manual.html](manual.html) です。利用者がブラウザに保存した記録やCSVはこの配布物に含みません。

## GitHub Pages での公開

このフォルダーの中身をリポジトリ直下に置き、Settings → Pages で Deploy from a branch、main、/ (root) を選択します。公開用のHTMLにビルドは不要です。

[操作マニュアル](manual.html) · [プライバシーポリシー](privacy.html) · [免責事項](disclaimer.html)

記録はブラウザの localStorage に保存します。別のドメインや以前の埋め込み版のデータは自動移行されません。練習手順はCSVで移行できますが、計測履歴は含まれません。

## 同梱コードと変更内容

スクランブル生成に [min2phase 0.0.1](https://www.npmjs.com/package/min2phase/v/0.0.1) の src/min2phase.js を使用しています。[配布元](https://github.com/cubing/min2phase.js) は Shuang Chen の [min2phase](https://github.com/cs0x7f/min2phase) に基づいています。

配布パッケージの著作権表示は Copyright (c) 2018 Lucas Garron です。パッケージの LICENSE.md は index.html の scrambleWorkerLicense に保持しています。本配布では package.json の指定に合わせて GPL-3.0-or-later を適用します。

2026年12月27日版での原版からの変更点は、乱数生成への crypto.getRandomValues と棄却法の使用、変数 c のローカル化、Web Worker との通信処理の追加です。変更後のソースは同じHTML内の scrambleWorkerSource にあります。
