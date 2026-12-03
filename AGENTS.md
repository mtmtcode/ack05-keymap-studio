# AGENTS.md

## プロジェクトの前提

- `index.html` 単体で動く、XPPen ACK05 向け Karabiner-Elements 設定エディター。サーバー、ビルド、インストールを必要としない構成を維持する。
- 設定はブラウザのローカルストレージ（`ack05studio-v1`）に保存される。プレビューの向きは別キー（`ack05studio-angle`、既定は 0°）に保存する。データ形式を変更する際は既存の保存データを読み込めるようにする。
- 対象はドライバなしの ACK05（vendor ID 10429 / product ID 514）。ホイール中央ボタンには割り当てられない。
- K10 は Esc とレイヤー操作に使う。アプリ別の編集はデフォルトレイヤーに限定し、追加レイヤーは全アプリ共通とする。長押しまでの時間は全キー共通の設定とする。

## 変更時の確認

- `index.html` の JavaScript を変更したら、少なくとも構文を確認する。

  ```sh
  node -e "const fs=require('fs'); new Function(fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*)<\/script>/)[1]); console.log('JavaScript syntax OK')"
  ```

- UI を変更したら、可能な環境で `index.html` をブラウザで開いて操作・表示を確認する。
- JSON の読み込み・出力や保存データに関わる変更では、短押し・長押し、レイヤー、アプリ別設定を含む例で出力と再読み込みを確認する。Karabiner JSON に含まれない編集情報は再読み込みで復元されない。
- 実機や Karabiner-Elements での動作を確認できない場合は、その旨を報告する。
