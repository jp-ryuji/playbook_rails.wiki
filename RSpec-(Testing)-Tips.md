- `find_by!`等を使って、exceptionを発生させる。

- 時間の比較には、`to_s`または`to_i`を使う。 
RubyのTimeオブジェクトは、データベースよりも高い精度のため。データベースから読み取った値はマイクロ秒の精度だが、メモリー内の表現はナノ秒になる。
ミリ秒の差異を気にしなくて良い場合は、`to_s`または`to_i`を使う。
```ruby
expect(user.created_at.to_s).to be >= Time.current.to_s
expect(user.created_at.to_i).to be >= Time.current.to_i
```

以下、見直し。

- expectの記述が、SUT（テスト対象システム）であるget :showの呼び出しよりも前になくてはならない。
https://journal.sooey.com/254

