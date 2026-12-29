# アニメリネーマー（anime_renamer）

しょぼいカレンダー（cal.syoboi.jp）や Wikipedia からサブタイトルを取得し、アニメの動画ファイル名を「作品名＋話数＋サブタイトル」の形式に一括で変更する Windows 向け GUI ツールです。

## 必要なもの
- Windows 10 / 11
- インターネット接続（しょぼいカレンダー・Wikipedia を参照します）
- ソース版のみ：Python 3.10 以降（python.org 版、Python Launcher を含める）

## インストール
### EXE 版（おすすめ・Python 不要）
1. [Releases](https://github.com/nonakaAI-0608/anime_renamer/releases/latest) から `anime_renamer_vX.Y.Z_exe.zip` をダウンロードして展開します。
2. フォルダの中の `アニメリネーマー.exe` をダブルクリックします（`_internal` フォルダも必要です）。

### ソース版
1. Releases の「Source code (zip)」をダウンロードして展開するか、`git clone` します。
2. `初回に実行.bat` をダブルクリックし、依存ライブラリ（requests / tkinterdnd2）を入れます。
   手動で入れる場合：`py -m pip install -r requirements.txt`
3. `起動.bat` で起動します。

## 使い方
1. 作品名で検索し、対象の作品を選びます。
2. 動画ファイルをドラッグ＆ドロップ（またはフォルダを指定）します。
3. 変更後のファイル名をプレビューで確認してから実行します。

### 元に戻す
リネームは履歴に残り、「直前の操作を元に戻す」「履歴から元に戻す…」で元の名前に戻せます（最新100件）。
同じ名前のファイルが既にある場合や、リネーム後のファイルが見つからない場合は、何も変更せずに中止します。

設定は `%APPDATA%\SyobocalRenamer\settings.json`、リネームの履歴は同じ場所の `rename_history.json` に保存されます。

## ライセンス
MIT License（[LICENSE](LICENSE)）。しょぼいカレンダーの API は節度を守って利用してください。
