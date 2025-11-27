# 情報科学プロジェクト実習I: 画像処理サービスを作ろう

### 担当教員

鶴田直也 naoya＠icl.is.utsunomiya-u.ac.jp (工学部9-510)

### 連絡事項

令和7年度 第1回目（10月2日 4コマ）は、9号館2階ネットワーク実験室で行います。
ノートPCを持参してください（なければ要相談）。

### 実験の主旨
カメラやスマートフォンの普及によってデジタル画像は身近な存在になり、それに伴って様々な画像加工アプリやサービスが登場してきた。本テーマでは、Pythonと画像処理ライブラリOpenCVを使ってコンピュータによる画像処理を体験しながら、画像データの構造と画像処理アルゴリズムの基礎を学ぶ。さらに、Djangoを使ってウェブアプリケーションへの実装にも挑戦する。

### 実験の概要
最初に、OpenCVのPython実装を使用して、画像処理の基本を学ぶ。実験では、Webアプリケーションフレームワークの一つであるDjangoを使用する。DjangoはWebアプリ開発を効率的に行うためのライブラリやツール類がまとめられており、Webアプリの骨組みを簡単に作ることができる。これに画像処理機能を組み込んで、画像処理サービスを作成する。具体的には、以下の内容に取り組む。

<dl>
  <dt>(1) OpenCVを利用した画像処理</dt>
  <dd>各種画像処理関数や畳み込みフィルターを試す。パラメータの変更によって出力画像がどのように変化するか観察し、フィルターの挙動を理解する。
  <img src="https://github.com/tsurutana/uu-isproject/blob/95f950fed5b27fa71eacff2f2888c704c9d03bf1/assets/thresholding.jpg">
  </dd>
  <dt>(2) Djangoを使用したWebアプリケーション開発</dt>
  <dd>Djangoの基本となるMVC(MVT)モデルについて学習し、Webアプリケーションを開発する。
  <img src="https://github.com/tsurutana/uu-isproject/blob/95f950fed5b27fa71eacff2f2888c704c9d03bf1/assets/rep.png" height="300">
  </dd>
  <dt>(3) 最終課題</dt>
  <dd>画像処理機能を自由に組み込んで、独自のWebアプリケーションを開発する。OpenCVに限らず、他のモジュールや公開されているプログラムを利用して、様々な画像処理機能を組み込んでよい。</dd>
</dl>

### 資料

* 本Repositoryとwiki [https://github.com/tsurutana/uu-isproject/wiki](https://github.com/tsurutana/uu-isproject/wiki)
* VS Code の使い方 [https://www.python.jp/python_vscode/windows/run/write_source.html](https://www.python.jp/python_vscode/windows/run/write_source.html)
* Pythonの学習 [https://learn.microsoft.com/ja-jp/training/modules/python-install-vscode/](https://learn.microsoft.com/ja-jp/training/modules/python-install-vscode/)

### 補足情報

<dl>
  <dt>普段の取り組みについて</dt>
  <dd>最終週は発表会を予定している（場所は未定）。それ以外の時はネットワーク実験室で行う。</dd>
  <dt>レポートの提出について</dt>
  <dd>作成したWebアプリのキャプチャ画像と、その解説を含むPDFファイル、およびDjangoのプロジェクトファイル一式を提出する。提出先は事前にアナウンスする。</dd>
</dl>


