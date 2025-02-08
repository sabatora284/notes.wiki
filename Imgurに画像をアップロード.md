**imgur に複数画像をアップロードするショートカット**

Geschar 25, レス 255 より

ショートカット Upload multi-images
> https://www.icloud.com/shortcuts/340e7d072d97462a8c55220a0ef891cd

**注意**
*   Geschar の **設定 > 書き込みの設定** で **書き込み画面で画像を選択する** を オンにして使用する
*   個人のギャラリーにアップロードするために**アクセストークン**が必要
*   PCでWEBブラウザとメモ帳を並べての作業をおすすめ

**アクセストークンの取得方法**
**[要約]**
1) imgurにユーザーカウントを登録
2) WEBブラウザから個人利用のimgurアプリAPI申請
3) WEBブラウザから個人利用アプリとしてアクセス
4) URLにアクセストークンが記述されている

**[手順]**
1) imgurにユーザーアカウントを登録
2) https://api.imgur.com/oauth2/addclient にアクセス

   * Application name  → 適当になにか入力
   * Authorization type → 上から2つ目の Oauth 2 authorization **without** a callback URL
   * Email: → 自分のメールアドレス
   
   [submit] すると ClientID と Client secret が得られるのでメモ帳にコピペする
   
3) ClientID を使って下記にアクセスする
   XXXXXXXX に 2) で取得した ClientID を入力する
   > https://api.imgur.com/oauth2/authorize?client_id=XXXXXXXX&response_type=token
   
4) imgurのトップに画面遷移するが URL欄にアクセストークンが記述されているのでメモ帳にコピペする
   > `https://imgur.com/#access_token="アクセストークン"&expires_in～(以下略)`

   > **[補足]** PhoneのSafariだけで完結させたいけど「4) imgurのトップに画面遷移する」のところでImgurアプリが起動してしまう場合

   > Safariでimgurを検索して、検索結果からimgurサイトを開く
   > 通常はリンクをタップするとImgurアプリが起動するが、リンクを長押しして「新規タブで開く」で開いた後はリンクをタップしてもImgurアプリが立ち上がらなくなる
   > (Geschar 28 レス 358)
   
5) ショートカット内の「自分のアクセストークンを入力する」の部分にアクセストークンをペーストする


**Geschar での画像アップロードについて**

Geschar はアプリから直接画像をアップロードする機能は無い。
代わりに iOS の共有機能が提供されていて、書き込み画面から画像を選択し共有シート経由で他アプリと連携することができる。
* Imgur 公式アプリ (バージョンによって動作したりしなかったり)
* Imgur が提供するショートカットインターフェース (205.02.07 現在動作エラーになる)

の安定動作や共有可能で他のアップローダーを使用するアプリが登場するといいな
