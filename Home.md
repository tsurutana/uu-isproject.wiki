# 画像処理サービスを作ろう

以下は、Windows用の説明です。

## 開発環境の準備

1. [Visual Studio Code](https://azure.microsoft.com/ja-jp/products/visual-studio-code)のインストール
1. Microsoft StoreからPythonをインストールする
1. 作業フォルダ`例: isproject`を作成しておく
1. PowerShellを開いて作業フォルダに移動し、仮想環境を作る
   ```shell
   cd isproject
   python -m venv venv
   ./venv/Script/activate
   ```
   <img width="589" alt="PowerShell_No-00" src="https://github.com/tsurutana/uu-isproject/assets/12691885/a89ffa93-76cc-4e54-94f2-4312ef8f9388">
1. プロンプトの先頭に(venv)が表示された状態で、必要なパッケージをインストールする
   ```
   pip install opencv-python matplotlib django
   ```
1. OpenCVのサンプルプログラムを動かしてみよう

## Djangoプロジェクトの作成

まずは、**プロジェクト**と呼ばれるデータベースやアプリの設定を集めたものを作成します。
詳しくは[チュートリアル](https://docs.djangoproject.com/ja/4.2/intro/tutorial01/)の「プロジェクトを作成する」と「開発用サーバー」を読みましょう。

1. 作業フォルダの下にプロジェクトファイルを入れるフォルダ`例: django1`を作成する
1. そのフォルダに移動し、プロジェクトファイルを作成する
   ```shell
   cd django1
   django-admin startproject config ./
   ```
1. VS Codeを開く
   ```shell
   code .
   ```
1. `setting.py`を書き換えて、言語とタイムゾーンを日本に設定する
   ```python
   # Internationalization
   # https://docs.djangoproject.com/en/4.2/topics/i18n/
   LANGUAGE_CODE = 'ja'
   TIME_ZONE = 'Asia/Tokyo'
   ```
1. サーバーを実行してから、ブラウザでローカルホスト [localhost:8000](http://localhost:8000) にアクセス（ロケットの画像が出れば成功）
   ```shell
   python manage.py runserver
   ```

## Djangoアプリの作成

1つのDjangoプロジェクトは複数のアプリを持つことができます。以下の手順でアプリを作成しましょう。

1. Djangoを起動したPowerShellで、Ctrl+Cを押してサーバーを停止する
1. アプリを作成する
   ```shell
   python manage.py startapp app01
   ```
1. `setting.py`にアプリを追加
   ```python
   INSTALLED_APPS = [
        ~~~
        'django.contrib.staticfiles',
        'app01',
   ]
   ```
1. URLとPython関数のマッピング
   * `app01/views.py`にリクエストがあったときに指定されたhtmlファイルを返す関数を追加する
      ```python
      def index(request):
          return render(request, 'app01/index.html')
      ```
   * `config/urls.py`を書き換えて、作成した関数とURLをマッピングする
      ```python
      urlpatterns = [
          path('admin/', admin.site.urls),
          path('', app01.views.index, name='app01')
      ]
      ```
   * `app01/templates/app01`フォルダに`index.html`を作成する


## リンク

* [Django ドキュメント](https://docs.djangoproject.com/ja/4.2/)
* [OpenCV: OpenCV-Python Tutorials](https://docs.opencv.org/3.4/d6/d00/tutorial_py_root.html) OpenCVのサンプル集
* [GitHub - Colorful Image Colorization](https://github.com/richzhang/colorization) モノクロ画像のカラー化を試したい人向け
