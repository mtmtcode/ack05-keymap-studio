# ACK05 Keymap Studio

XPPen ACK05 の Karabiner-Elements 用キーマップを、ブラウザ内で編集するツールです。サーバーやインストールは不要です。

![ACK05 Keymap Studio の画面](docs/screenshot.png)

## 使い方

1. `index.html` をブラウザで開きます。
2. 必要に応じて「JSON を読み込む」から ACK05 の Complex Modifications ファイルを選びます。
3. プレビューのキー、対象アプリ、レイヤーを選び、動作を編集します。
4. 「JSON を出力」で確認し、ダウンロードします。
5. 出力したファイルを `~/.config/karabiner/assets/complex_modifications/` に配置し、Karabiner-Elements の Complex Modifications で追加・有効化します。同じ ACK05 に対する既存のルールは無効にしてください。

設定はブラウザのローカルストレージに保存されます。Karabiner JSON に含まれない編集情報（未使用のアプリなど）は JSON の再読み込みで復元されません。

## 対応環境・制限

- macOS、Karabiner-Elements、ドライバなしの XPPen ACK05（vendor ID 10429 / product ID 514）を想定しています。
- ホイール中央のボタンはドライバなしではイベントを出さないため利用できません。
- 長押しとレイヤー操作は実機で確認してください。
- 読み込みで変換できないルールは一覧に表示され、出力には含まれません。
- シェルコマンドは使用する Mac の環境に依存します。内容を確認してから有効化してください。

## ライセンス

[MIT License](LICENSE)
