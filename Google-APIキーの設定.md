# 前提
Simple GA4 Rankingプラグイン利用時
Google API キーの取得するためには、計測する GA アカウントが必要です。

# Google APIキーの取得方法
参照：https://dev.classmethod.jp/articles/ga-api-v4/

1. Google Cloud Platform で新規プロジェクト作成します。
2. APIとサービスへ進み、ライブラリをクリックする。
以下の2つを有効にしてください。
    - Google Analytics API
    - Analytics Reporting API

3. 認証情報から認証情報の作成を選択し、「OAuthクライアントID」を選択します
4. 作成以下の通り入力・表示されているかを確認してください。
    - アプリケーションの種類: 「Webアプリケーション」を選択
    - 名前: 任意
    - 承認済みの JavaScript 生成元: `https://www.example.com`
    - 承認済みのリダイレクト URI:  `https://www.example.com/wp-admin/options-general.php?gapiwp-analytics`

    ※ `https://www.example.com` の箇所は各環境の URL にあわせる
5. 完了後は以下の2つの文字列が表示されるので、控えてください。
    - クライアントID
    - クライアントシークレット

# WordPressでのGoogle APIキーの設定方法
## 設定→ Google Analytics設定 へ移動する
1. 取得したAPIキーで設定
2. 一旦保存すると連携するGAプロパティが表示されるので選択しておく