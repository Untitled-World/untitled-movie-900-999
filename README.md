# untitled-movie-900-999

プロジェクトセカイのmovie（movie/gacha）のうち、ガチャ番号900-999番台のアセットを配置するリポジトリ。

## 中身

公式アセット（アセットバージョン7.1.0.95時点、全93バンドル）から抽出した動画ファイル（MP4とMovieBundleBuildData.json）を、バンドル単位のフォルダに配置しています。

- バンドル名のフォルダへ、そのバンドルの動画（MP4）とMovieBundleBuildData.jsonをそのままの名前で置いています
- `bundles/`フォルダに、バンドル本体（復号済みのファイル）もそのまま置いています
- `index.json`に、全ファイルのパス・SHA-256・サイズ・寸法の一覧があります
- `repo.json`に、このリポジトリの種別とURLの組み立て方が書いてあります

配信はGitHub Pages経由です（https://untitled-world.github.io/untitled-movie-900-999/）。
