*Read this page in [English](Commands)*

# コマンド
> **ご注意:** 以下のコマンドはすべて管理者権限を必要とします。

|コマンド|できること|概要|
|---|---|---|
|`/tailormade set dyeCost <multiplier>`| 染色コスト設定 | 仕立て時に必要なインクの量を設定します。デフォルトの消費量に掛け合わされる係数を小数で指定してください（デフォルト `1.0`）。 |
|`/tailormade getAllPatterns`| 一覧取得 |現在登録されているすべてのデザインを取得し、それらの名前、ID、デザイナーのIDをチャットメッセージに表示します。|
|`/tailormade create template <inputFileName> <outputFileName>`| テンプレートファイル作成 | `inputFileName` に指定した `.nbt` ファイルを読み込み、 `.json` に変換して `outputFileName` に指定した名前で保存します。 <br><br>*なお、読み込む `nbt` ファイルは `tailormade_exports` フォルダ（通常、シングルプレイならば `.minecraft` 配下、マルチプレイならマルチの実行ファイル設置場所にあります）に設置されている前提であり、また、出力される `json` ファイルは `tailormade_templates` フォルダに配置されます。* |
|`/tailormade oldData count`| 古い形式のデータ数取得 | `v1.0.0` 時代の、変換が必要なデータの数をカウントします。|
|`/tailormade oldData merge`| 古い形式のデータ移植 | `v1.0.0` 時代の古いデータを現行の保存形式に変換します。|
|`/tailormade oldData cleanUp`| 古い形式のデータ削除 | `v1.0.0` 時代の古いデータを削除します。先立って `merge` が行われていない場合は実行されません。|
