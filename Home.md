# 画像処理サービスを作ろう

以下は、Windows用の説明です。

## 開発環境の準備

1. [Visual Studio Code](https://azure.microsoft.com/ja-jp/products/visual-studio-code)のインストール
1. Microsoft StoreからPythonをインストールする
1. プロジェクトファイルを入れるフォルダを作成しておく
1. そのフォルダ内に仮想環境を作る
   ```
   python -m venv venv
   ./venv/Script/activate
   ```
1. 必要なパッケージのインストール
   ```
   pip install opencv-python matplotlib django
   ```

## Djangoプロジェクトの作成

まずは、**プロジェクト**と呼ばれるデータベースやアプリの設定を集めたものを作成します。
詳しくは[チュートリアル](https://docs.djangoproject.com/ja/4.2/intro/tutorial01/)の「プロジェクトを作成する」と「開発用サーバー」を読みましょう。

1. プロジェクトファイルを作成する
   ```
   django-admin startproject config ./
   ```
1. `setting.py`を修正して、言語とタイムゾーンを日本に設定する
   ```
   LANGUAGE_CODE = 'ja'
   TIME_ZONE = 'Asia/Tokyo'
   ```
1. サーバーを実行してローカルホスト [localhost:8000](http://localhost:8000) にアクセス（ロケットの画像が出れば成功）
   ```
   python manage.py runserver
   ```

## Djangoアプリの作成

## リンク

* [Django ドキュメント](https://docs.djangoproject.com/ja/4.2/)
* [OpenCV: OpenCV-Python Tutorials](https://docs.opencv.org/3.4/d6/d00/tutorial_py_root.html) OpenCVのサンプル集
* [GitHub - Colorful Image Colorization](https://github.com/richzhang/colorization) モノクロ画像のカラー化を試したい人向け
