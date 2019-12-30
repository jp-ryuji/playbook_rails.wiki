### 前提
* HTTPはstateless
* SPA時の対応を調べる
* 暗号化する

### Understand the basic things
※説明、例、対策付きで

* SQL Injection
* CSRF （Anti CSRF tokens)
  * 防ぎ方
    * formをHTTP GETする際に、暗号論的擬似乱数値（いわゆるnonce）を、Cookie値またはセッション、およびformのhidden値として発行し、HTTP POST時にその両者の値の同一性を検証する（in every POST, PUT and DELETE request）。
    * （簡易な方法）HTTPのRefererを取得し照合することによって外部サイトからの不正なPOSTを判別できる。
      * 第三者のサイトから、Refererを偽造したPOSTを送信させることは不可能であるため、Referer値をチェックすることで不正な送信を検出できる。
      * 中にはHTTP Refererを出力しないブラウザも存在する。
    * SPAだけなら、CORSでも対応可能（※自身のOriginからのみリクエストを受け付ける）。しかし、ネイティブアプリがあると使えない。
* Session Hijack
* XSS
* HTTP Header Injection

* [CORS](https://developer.mozilla.org/ja/docs/Web/HTTP/CORS) / Same Origin Policy / Cross Domain Access Control
  * 同一オリジンの条件は、「プロトコル、ホスト名、ポート番号」が一致する事。
  * [プリフライトリクエスト](https://developer.mozilla.org/ja/docs/Web/HTTP/CORS#Preflighted_requests)
  * Access-Control-Allow-Origin: your-web-site （`*` とした場合は、全てのドメインにリソースを許可する）
  * Access-Control-Allow-Headers: Content-Type
* cookie（browserのデータ保存領域）
  * クライアント側にデータを持つため、複数サーバ環境下でも問題ない。
  * Railsでは、機密データ保存のために署名済みcookie jarと暗号化cookie jarを利用することもできます。
    * https://api.rubyonrails.org/classes/ActionDispatch/Cookies/ChainedCookieJars.html#method-i-encrypted
  * Use http only flag to avoid XSS attacks
* session
  * RailsではCookieがデフォルトで使われ、かつRailsでの推奨セッションストアでもある。
  * DBやKVSなどに変更することも可能。
  * ログアウトボタンを付ける。

* XHR（XMLHttpRequest）

* Social Engineering

### References

* http://guides.rubyonrails.org/security.html
* https://railsguides.jp/security.html (Japanese)
* https://www.ipa.go.jp/security/vuln/websecurity.html
* OWASP Top 10 Web Application Security Risk

### References (videos)

* https://www.youtube.com/watch?v=eWEgUcHPle0

