# ComicReader

**Ubuntu 向けの、PC とタブレットで使えるコミックリーダーです。**

ローカルフォルダーや SMB 2/3 の共有をライブラリに登録し、ZIP / CBZ / RAR / CBR の書庫を読み取り専用で閲覧できます。ライブラリ検索、読書位置の保存、前回の書庫からの再開にも対応しています。

> V1.0.6 は Ubuntu 26.04 amd64 向けです。別の Ubuntu バージョンや CPU アーキテクチャでの動作は確認していません。

macOS版のソースとビルド手順を公開しています。Apple M4 / macOS 27.2.1 (26B131)で合成CBZの画面表示を確認済みです。Qtのライセンス通知と同梱モジュールの整理が終わっていないため、現時点で`.app`は配布していません。RAR/CBRにも対応していません。進捗とビルド手順は [`platforms/macos/README.md`](platforms/macos/README.md) を参照してください。

## 主な機能

- ZIP / CBZ をローカルまたは SMB 共有から閲覧
- RAR / CBR をローカルから閲覧（RAR5 ソリッド書庫など、一部形式には制限があります）
- 単ページ・見開き表示、画面中央への画像配置、右綴じ・左綴じ、ページ移動と進捗表示
- 見開き時は綴じ方向に合わせてページを配置し、表紙は単独表示
- ライブラリの索引、検索、スキャン中止、登録場所の解除
- 前回の書庫とページ位置の再開、書庫の続きを開く
- 次ページの先読みと、見開き両ページ準備後の一括切替
- 書庫や画像を開けない場合の診断メッセージ表示
- PC ウィンドウ表示とタブレット全画面表示
- タブレットの検索欄をタップすると、IBus/Mozcが利用可能な環境では日本語入力へ切替
- 読書設定の保存。SMB パスワードは Linux Secret Service に保存し、SQLite には格納しません

このアプリは書庫と共有を読み取り専用で扱います。元ファイルを編集・削除しません。Nextcloud / WebDAV、SMB 上の RAR / CBR 直接閲覧、暗号化書庫は未対応です。

## インストール

GitHub Releases から `comicreader_1.0.6_amd64.deb` をダウンロードします。ダウンロード先のフォルダーで次を実行してください。既存バージョンの更新にも同じコマンドを使えます。

```sh
sudo apt install ./comicreader_1.0.6_amd64.deb
```

アプリメニューから ComicReader を起動できます。端末からは `comicreader` で起動できます。初回起動後、ライブラリで「場所を追加」からローカルフォルダーまたは SMB 接続を登録してください。SMB のパスワード保存には Linux デスクトップの Secret Service が必要です。

アプリ本体を削除するには:

```sh
sudo apt remove comicreader
```

読書履歴、設定、ライブラリ索引は `~/.local/share/ComicReader/` に残ります。保存済みSMB認証情報もLinux Secret Serviceに残ります。認証情報も消す場合は、アンインストール前にアプリのライブラリ画面からSMB登録場所を解除してください。

アプリを終了し、読書履歴・設定・索引も完全に消す場合は、必要なデータを退避したうえで、次のコマンドを実行します。この操作は元に戻せません。

```sh
rm -r ~/.local/share/ComicReader
```

## ソースからのビルド

V1 の `.deb` は Ubuntu 26.04 amd64 / Python 3.14 向けです。ビルドと依存パッケージの詳細は [`packaging/README-deb.md`](packaging/README-deb.md) を参照してください。

```sh
PYTHON_BIN=.venv/bin/python packaging/build_deb.sh
```

開発依存を準備した環境では、テストを次のように実行できます。

```sh
python -m unittest discover -s tests
```

## 制限と既知事項

- RAR5 ソリッド書庫のページ展開は保証されません。暗号化書庫は未対応です。
- SMB から直接開ける書庫は ZIP / CBZ です。SMB 上の RAR / CBR は未対応です。
- RAR / CBR 対応のため LGPL-2.1 の `unar` と実行時ライブラリを Ubuntu amd64 用に同梱しています。通知、ライセンス、対応ソースは [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) と `app/vendor/rar/` にあります。
- `.deb` の配布対象は Ubuntu 26.04 amd64 です。他環境ではインストールや動作を検証していません。
- Nextcloud / WebDAV は将来対応の候補ですが、V1 では実装・検証していません。

## プライバシーとデータ

読書履歴、設定、ライブラリ索引は端末内に保存されます。アプリはテレメトリーを送信しません。書庫の内容は配布物に含みません。接続情報と認証情報の扱いは [`docs/smb-network.md`](docs/smb-network.md) を参照してください。

## ライセンス

アプリ本体、独自アセット、プロジェクト文書は MIT License です。第三者コンポーネントには各自のライセンスが適用されます。配布・改変時は [`LICENSE`](LICENSE) と [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) を確認してください。

不具合報告や改善案は GitHub Issues に歓迎します。寄稿方針は [`CONTRIBUTING.md`](CONTRIBUTING.md) をご覧ください。

---

## English

ComicReader is a comic reader for Ubuntu desktops and tablets. It browses local folders and SMB 2/3 shares, and reads ZIP, CBZ, RAR, and CBR archives in read-only mode. V1.0.6 targets Ubuntu 26.04 on amd64; other versions and architectures have not been verified.

The reader includes single-page and spread modes, right-to-left and left-to-right binding, library indexing and search, reading progress, resume, and tablet full-screen mode. Local RAR/CBR support uses the bundled LGPL-2.1 `unar` helper. RAR5 solid archives and encrypted archives are not guaranteed or supported. SMB archive access currently supports ZIP/CBZ only. Nextcloud/WebDAV is deferred and has not been tested.

Install or upgrade from the directory containing the downloaded package with `sudo apt install ./comicreader_1.0.6_amd64.deb`. Remove the application with `sudo apt remove comicreader`. Reading history, settings, and library indexes remain under `~/.local/share/ComicReader/`; remove that directory manually only when you intend to permanently erase them. Remove SMB locations in the app before uninstalling if their saved Secret Service credentials should also be deleted. See [Debian package notes](packaging/README-deb.md), [third-party notices](THIRD_PARTY_NOTICES.md), and the [MIT license](LICENSE). The app sends no telemetry.
