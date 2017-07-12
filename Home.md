# 接続情報
## 本番環境
- レシピサーバ: [recipe.roy29fuku.com](http://recipe.roy29fuku.com)
- 画像解析サーバ: [food.roy29fuku.com](http://food.roy29fuku.com)
## 仮想環境 
- レシピサーバ: [vrecipe.roy29fuku.com](http://vrecipe.roy29fuku.com)
- 画像解析サーバ: [vfood.roy29fuku.com](http://vfood.roy29fuku.com)


# 概要
- 食材の画像をアップロードすると食材を認識する
- 認識した食材をAPIに投げる
- DBからマッチするレシピを探してきて返却
- レシピが表示される

# 役割分担
- 杉浦: [ウェブサイト(recipe-web)](https://github.com/roy29fuku/psi_basic_pro/wiki/2_1_%E3%82%A6%E3%82%A7%E3%83%96%E3%82%B5%E3%82%A4%E3%83%88)
- 山田: [画像認識(recipe-detect)](https://github.com/roy29fuku/psi_basic_pro/wiki/2_2_%E7%94%BB%E5%83%8F%E8%AA%8D%E8%AD%98)
- 米倉: [レシピAPI(recipe-api)](https://github.com/roy29fuku/psi_basic_pro/wiki/2_3_%E3%83%AC%E3%82%B7%E3%83%94API)

# 期限
- 

# 使い方 (*注意*開発サーバでしか動かせない)
## djangoアプリの起動
- recipe-web/ ディレクトリで`python manage.py runserver 0.0.0.0:8000`
- localhost:8000にアクセスしてウェブサイトを確認する
## flaskアプリの起動
- recipe-detector/ ディレクトリで`python detect_api.py`
- localhost:5000をリッスンするAPIサーバが立ち上がる（GETでアクセスするとHello, World!が表示される）
## 画像アップロード
- djangoアプリのトップページのフォームから画像をアップロード
- django内で画像ファイルをベクトルに変換し、flaskにPOST
- flask内で学習済みモデルから食材を同定、食材のリストを返却する（将来的には複数検知する予定なので拡張性を持たせる）
- django内で返ってきた食材名（英語）に応じた検索キーワード（日本語）でレシピを検索
- 検索結果を表示