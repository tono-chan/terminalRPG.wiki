Welcome to the terminalRPG wiki!

## ディレクトリ構成

```
project root/
  |
  |-- cmake/                # Cmake用設定置き場
  |-- include/              # C++用ヘッダーファイル置き場
  |-- lib/                  # ライブラリ用ディレクトリファイル
  |     | - CmakeLists.txt  # ライブラリ用設定ファイル
  |     |- util/            # ライブラリー その一
  |     └ -...
  |
  | --test/                 # テスト用ディレクトリ
  |    |- CmakeLists.txt    # テスト用設定ファイル
  |    |- awesome/          # テスト その一
  |     ...
  |-- CmakeLists.txt        # ビルド設定用ファイル
  |-- main.cpp              # 実行ファイル
  ...
```



## 使用ライブラリ

| ライブラリ名 | 概要         |
|:-------------|:-------------|
| ncurses      | terminal制御 |
| gtest        | cunit test   |

ubuntu (16.04) の場合、以下のコマンドでライブラリがインストールできる。

```shell
sudo apt install libncurses5-dev
```
