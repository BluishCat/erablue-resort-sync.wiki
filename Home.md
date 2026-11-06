# erablue_resort 同期アプリ Wiki

era バリアント「[erablue_resort](https://github.com/erablue-resort/erablue_resort)」の
**本体の更新 → 追加画像（顔グラ）の取得 → ゲームフォルダへの同期** を、ボタン一つで行う Windows 用アプリです。

![メイン画面](https://raw.githubusercontent.com/wiki/BluishCat/erablue-resort-sync/images/main.png)

> [!NOTE]
> 非公式ツールです。erablue_resort の開発チームとは関係ありません。
> 不具合や要望は [Issues](https://github.com/BluishCat/erablue-resort-sync/issues) へお願いします（本体側には問い合わせないでください）。

## 目次

| ページ | 内容 |
|---|---|
| [[インストールとアプリの更新]] | 必要なもの、導入、初回の流れ、アプリ自体の更新 |
| [[画面と使い方]] | 画面の各部分、ボタンの働き、ログの見かた |
| [[同期のしくみ]] | 何がコピーされ、何が消え、何が守られるか |
| [[追加画像]] | 顔グラの取得のしかた、自分で入れた画像、取り込まない画像 |
| [[詳細設定]] | 保存先、ハードリンク、上書き対象・保護対象、config.txt |
| [[旧更新アプリからの移行]] | 「erablue_resort更新アプリ」を使っていた人向け |
| [[よくある質問]] | 困ったときに |
| [[アンインストール]] | アプリをやめるとき |

## できること

| 機能 | 内容 |
|---|---|
| 本体の更新 | GitHub の最新版と前回取り込んだ版を比べ、変わったファイルだけを取得します。変更がなければダウンロードしません |
| 追加画像の取得 | 本体 Wiki に載っている Dropbox の共有フォルダから、まだ取り込んでいない zip だけを取得します |
| 同期 | 本体と追加画像をゲームのフォルダに反映します。セーブデータなどの保護対象は触りません |
| まとめて更新 | 上の 3 つを順に実行し、必要ならそのままゲームを起動します |
| 退避 | 同期で消したファイルは捨てずに、直近 10 回分を退避しておきます |

## リンク

- [最新版のダウンロード（Releases）](https://github.com/BluishCat/erablue-resort-sync/releases/latest)
- [不具合の報告・要望（Issues）](https://github.com/BluishCat/erablue-resort-sync/issues)
- [erablue_resort 本体の Wiki](https://github.com/erablue-resort/erablue_resort/wiki)（本体データ・顔グラ画像の配布元）
