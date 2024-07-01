### 要約
Captchaは有効な`cf_clearance`を指定してあげることで回避できる

### `cf_clearance`について
2024/7/1より、サイト全体にCaptcha(Turnstile)が追加されました。  
このCaptchaは以下の条件を満たす場合に、回避することができます。
- CookieにTurnstileチャレンジ合格済の`cf_clearance`が設定されている
- チャレンジに合格した時のUserAgentと現在の環境のUserAgentが同一
- チャレンジに合格した時のIPと現在の環境のIPが同一

なお`cf_clearance`の有効期限は1年間のため、最低でも1年おきに更新が必要かと思われます。(要検証)

### 取得方法
1. このソフトウェアを実行したい環境にVPN等で接続
3. 任意のWebブラウザから対象のサイトにアクセスし、表示されたTurnstileチャレンジに合格する
4. ブラウザの開発者ツールを起動
5. Cookieから`cf_clearance`をコピー

#### 取得例 (Chrome)
1. Applicationタブに移動
2. 画面左の `Storage` -> `Cookies` -> 対象のWebサイトをクリック
3. 画面中央に並ぶCookie一覧から `cf_clearance` を選択
4. 画面下部に値が表示されるのでコピー

![image](https://github.com/hideki0403/fanbox-api/assets/27853966/a0268415-37bd-402b-baac-ed00320de34b)  
