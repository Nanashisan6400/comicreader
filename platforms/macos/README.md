# macOS 版

macOS版はUbuntu版と同じリポジトリで開発し、書庫処理・読書状態・QML画面を共有します。macOS固有のビルド、OS連携、アーカイブデコーダーはこのディレクトリで管理します。最初の対象はApple Silicon Mac上のローカルZIP/CBZ読書です。

## 現在の状態

- Apple Silicon / macOSでソース起動と、PyInstallerによる`.app`ビルドを確認済み。
- ビルドした`.app`から合成CBZをライブラリへ登録し、書庫を開いて1ページ目を表示できることを確認済み。
- ZIP/CBZ、SQLiteの読書状態・設定、QML画面は共通実装です。
- SMB認証情報は`keyring`が選ぶmacOS Keychainを使います。実サーバー接続とKeychainへの実資格情報の読み書きは未検証です。
- RAR/CBRデコーダーはUbuntu x86_64用しか同梱していません。macOS版ではRAR/CBRを読めません。
- ローカルビルドはDeveloper ID署名・公証をしていません。さらに現在のPyInstaller出力には未使用のGPLv3限定Qt Quick Timeline / Virtual Keyboard関連ファイルが含まれ、Qtのライセンス通知と対応ソースも`.app`に添付していません。このため`.app`はGitHubで配布していません。
- Intel Mac対応と最低macOSバージョンは未決定です。

## ソース起動

依存パッケージを入れたPython仮想環境から起動します。

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -e .
.venv/bin/python -m app.main
```

テスト:

```sh
.venv/bin/python -m unittest discover -s tests -v
```

## Apple Silicon `.app` のビルド

動作確認済みの実機はApple M4、macOS 27.2.1 (26B131)です。`.app`のビルドは同じMacでPython 3.14.10、PyInstaller 6.22.3を使いました。Python 3.14の仮想環境にランタイム依存とビルド依存を入れます。

```sh
python3.14 -m venv .venv-macos
.venv-macos/bin/python -m pip install -e .
.venv-macos/bin/python -m pip install -r platforms/macos/requirements-build.txt
PYTHON_BIN="$PWD/.venv-macos/bin/python" platforms/macos/build_app.sh
```

生成先は`platforms/macos/dist/ComicReader.app`です。Finderから開くか、次で起動します。

```sh
open platforms/macos/dist/ComicReader.app
```

## 残っている検証

1. クリーンなユーザー環境で`.app`を起動し、合成CBZの複数ページ移動と読書位置復元を確認する。
2. 未使用のGPL限定Qtモジュールを`.app`から除外し、実行に必要なモジュールだけで動くことを確認する。
3. Qt/PySideのライセンス本文、第三者通知、対応ソース、LGPLの再リンク条件を整理し、`.app`の配布条件を満たす。
4. 実際の外付けボリューム切断後に索引が削除扱いにならないことを確認する。
5. SMB接続とKeychain保存を、明示的に許可されたテストアカウントで確認する。
6. macOS向けRARデコーダーとランタイムのライセンス・ソース提供条件を確認する。
7. 最低macOSバージョン、Intel対応、Developer ID署名、公証、配布方法を決め、クリーン環境で初回起動とアップデートを確認する。
