### Useful gems with initial settings
> There're notes on some of the PRs ([example](https://github.com/jp-ryuji/setup_rails/pull/5)). Read them carefully.

  * [PR with setup_* or set-up-* in the setup_rails repository](https://github.com/jp-ryuji/setup_rails/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclosed+setup)
    - [ ] [Set up .ruby-version](https://github.com/jp-ryuji/setup_rails/pull/1)
    - [ ] [Set up slim](https://github.com/jp-ryuji/setup_rails/pull/4)
    - [ ] [Set up rspec and factory bot](https://github.com/jp-ryuji/setup_rails/pull/5) ※You should also set up `fuubar` .
    - [ ] [Set up capybara](https://github.com/jp-ryuji/setup_rails/pull/6)
    - [ ] [Set up bullet](https://github.com/jp-ryuji/setup_rails/pull/7)
  * [PR with setup_* or set-up-* in the twitter_clone_ruby repository](https://github.com/jp-ryuji/twitter_clone_ruby/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclosed+setup)
    - [ ] [Set up rubocop and overcommit](https://github.com/jp-ryuji/twitter_clone_ruby/pull/10)
    - [ ] [Set up webpacker](https://github.com/jp-ryuji/twitter_clone_ruby/pull/14)
    - [ ] [Set up scss lint](https://github.com/jp-ryuji/twitter_clone_ruby/pull/19)
    - [ ] [Set up slim lint](https://github.com/jp-ryuji/twitter_clone_ruby/pull/20)
    - [ ] [Set up eslint](https://github.com/jp-ryuji/twitter_clone_ruby/pull/21)
    - [ ] [Set up bundler audit](https://github.com/jp-ryuji/twitter_clone_ruby/pull/25)
    - [ ] [Set up brakeman](https://github.com/jp-ryuji/twitter_clone_ruby/pull/26)
    - [ ] [Set up lograge](https://github.com/jp-ryuji/twitter_clone_ruby/pull/320)

The followings are especially important/useful.

- [rspec](https://github.com/rspec/rspec) and [factory_bot](https://github.com/thoughtbot/factory_bot)
- [capybara](https://github.com/teamcapybara/capybara)
- [bullet](https://github.com/flyerhzm/bullet)
- [rubocop](https://github.com/bbatsov/rubocop)
  ```
  group :development do
    gem 'rubocop', require: false
    gem 'rubocop-performance', require: false
    gem 'rubocop-rails', require: false
    gem 'rubocop-rspec'
  end
  ```
- [eslint](https://eslint.org/)
- [slim_lint](https://github.com/sds/slim-lint)
- [scss-lint](https://github.com/brigade/scss-lint) (You might want to think of using [Stylelint](https://www.npmjs.com/package/stylelint) instead)
- [brakeman](https://github.com/presidentbeef/brakeman)
- [bundler-audit](https://github.com/rubysec/bundler-audit)
- [overcommit](https://github.com/brigade/overcommit)
- [seed-fu](https://github.com/mbleigh/seed-fu) Advanced seed data handling for Rails, combining the best practices of several methods together.
- [ridegepole](https://github.com/winebarrel/ridgepole)
  - Don't modify the existing migration files. If you want to do so, use the gem.
- [rack-mini-profiler](https://github.com/MiniProfiler/rack-mini-profiler)
- [derailed_benchmarks](https://github.com/schneems/derailed_benchmarks) Go faster, off the Rails - Benchmarks for your whole Rails app
- [RubyCritic](https://github.com/whitesmith/rubycritic) A Ruby code quality reporter
- [rails_best_practices](https://github.com/flyerhzm/rails_best_practices) a code metric tool for rails projects
- [sandi_meter](https://github.com/makaroni4/sandi_meter) Static analysis tool for checking Ruby code for Sandi Metz' rules
- [rubycritic](https://github.com/whitesmith/rubycritic) A Ruby code quality reporter
  > It wraps around three static analysis gems - Reek (ruby code smells), Flay (code duplication detection) and Flog (ABC metrics).
- [lograge](https://github.com/roidrage/lograge)
- [rack-cors](https://github.com/cyu/rack-cors) - Rack Middleware for handling Cross-Origin Resource Sharing (CORS), which makes cross-origin AJAX possible.
- [email_validator](https://github.com/balexand/email_validator) - An email validator for Rails.

### Tips on gems

https://qiita.com/luigiii/items/4223e929a97bd56bf743#gems

There’re some options (gems) that are better than the default ones (But they can change as the time passes by).
* Database
  * `Postgresql` (or `MySQL`) instead of `sqlite`, obviously.
    > `Postgresql` is more widely used and preferred in the Rails world. (See: [Rails survey](http://rails-hosting.com/))
  * In case of MySQL, the `database.yml` and `schema.rb` should be as follows.
    ```yaml
    # database.yml

    adapter: mysql2
    encoding: utf8mb4
    charset: utf8mb4 → utf8mb4_bin
    collation: utf8mb4_general_ci → utf8mb4_bin
    ```
    ```ruby
    # schema.rb

    create_table "applicants", force: :cascade, options: "ENGINE=InnoDB DEFAULT CHARSET=utf8mb4" do |t|
      ...
    end
    ```

* Testing framework
  * [`rspec`](https://github.com/rspec/rspec) (+ [`capybara`](https://github.com/teamcapybara/capybara)) instead of `minitest`
* Fixture
  * [`factory_bot`](https://github.com/thoughtbot/factory_bot) instead of `fixture`
* View template engine
  * [`slim`](https://github.com/slim-template/slim) instead of `erb` (`erb` is ok though. `haml` is another option, but `slim` is better.)

Gems that are frequently used
* [`rbenv`](https://github.com/rbenv/rbenv) (not gem)
* debugging
  * `pry` (binding.pry) or `byebug`
* authentication
  * [`devise`](https://github.com/plataformatec/devise) (Some people prefer [`sorcery`](https://github.com/Sorcery/sorcery) because `devise` is hard to customize and complicated. But `sorcery` doesn't support multiple models by default.)
* pagination
  * [`kaminari`](https://github.com/kaminari/kaminari)
* database (to avoid N + 1 queries)
  * [`bullet`](https://github.com/flyerhzm/bullet) (You should know what N + 1 queries is)
    > If you're not sure what N + 1 queries is, refer to https://semaphoreci.com/blog/2017/08/09/faster-rails-eliminating-n-plus-one-queries.html
* file upload
  * [`carrierwave`](https://github.com/carrierwaveuploader/carrierwave)
    * https://infinum.co/the-capsized-eight/best-rails-image-uploader-paperclip-carrierwave-refile
    * (update) `ActiveStorage` might be the first option on Rails5.2 or later.
  * [`minimagick`](https://github.com/minimagick/minimagick) (Don’t use rmagick since it’s notorious for memory-leak. (updated) [It seems to be fixed.](https://watson.hatenablog.com/entry/2019/06/15/174638))
    > https://watson.hatenablog.com/entry/2019/06/15/174638
    > 
    > ImageMagick + RMagick のメモリリーク問題は、上記で改修されたとは書かれています（試したことないですが）。
    > RMagickは長らく非推奨だったと思うので、minimagick（+ ImageMagick）使っていました。
  * [`fog-aws`](https://github.com/fog/fog-aws) (or AWS official gem, [`aws-sdk-s3`](https://github.com/aws/aws-sdk-ruby))
    > Don't use aws-sdk if not needed. You can use aws-sdk-s3 though.
* configuration
  * [`config`](https://github.com/railsconfig/config)
  * [`dotenv-rails`](https://github.com/bkeepers/dotenv)
* API
  * [`active_model_serializers`](https://github.com/rails-api/active_model_serializers) (It's not well maintained. [`fast_jsonapi`](https://github.com/Netflix/fast_jsonapi) can be an option. It's faster. [`jbuilder` is slow.](http://evanjmg.com/code/2016/03/20/Speed-Up-Rails-API.html))
    * [Japanese article on Gems on JSON API.](https://note.mu/teitei_tk/n/nc6309350648a)
  * [`jwt`](https://github.com/jwt/ruby-jwt)

***

### Caution when you think of using gem
#### Gemを使おうと思ったときには、以下のことを気にかけること。
* Gemを使おうと思ったときには、一度考え直してみる。Gemを使えば簡単だが、しかし、、、
  * メモリフットプリントが増える。
  * アップグレード時にハマるかも。
    * Railsのアップグレード時
    * Gem自体のアップグレード時
  * Gemの動作をきちんと理解していないと、ブラックボックスになりうる。
  * 動作はGem任せなので、ちょっとした変更が難しくなることも （Gemにモンキーパッチを当てることは止めたほうがいい。Gemのアップグレード時に苦労する）。
* 機能はニーズを満たしているか？逆に、Gemの機能がニーズに対して過大な場合は、自分で実装することも考える。
* ドキュメントはよく書かれているか？
* Githubの `Used by`、`Star`の数と、`Latest commit`（メンテナンスされているか）。

#### When you think of using gem, check the followings.
* Think twice when you think of using gem. It's easy, but ...
  * It increases memory footprint.
  * You might get stuck with upgrading ...
    * Rails (Rails gets rid of backward compatibility easily)
    * the gem itself (gem depends on other gems oftentimes).
  * It could be blackbox if you don't understand the gem's behavior enough.
  * The function depends on the gem, so it might not be easy to change the behavior. (And monkey patching to a gem is not recommended. Then you might get stuck with upgrading the gem.)
* Function (to see if it covers your needs. If the gem provides too many functions you don't need, you should implement the function yourself.) 
* Documents
* Star (to see if it's widely used/supported)
* Latest commit (to see if it's well maintained)

One example is [squeel](https://github.com/activerecord-hackery/squeel). It was widely used, but the last update is 5 Feb 2015 as of Aug 2002.

***

### [Ruby Gems and Tools for building CLI programs](https://lab.hookops.com/ruby-cli-gems.html)
> You should refer to this when needed.

### Gems for refactoring
- [https://github.com/evilmartians/terraforming-rails](https://github.com/evilmartians/terraforming-rails) Terraforming legacy Rails applications guides and tools
- https://texta.pixta.jp/entry/2017/05/25/123845
- https://techracho.bpsinc.jp/hachi8833/2019_09_30/81111

### Gems for background jobs
- sidekiq or resque
  - sidekiqの方が圧倒的に使われているが、 [memory bloatの問題がある](https://jp.quora.com/purodakushon-no-Rails-sa-ba-no-riyou-memori-ga-hitasura-zouka-shi-tei-ku-you-na-kyodou-wo-kansoku-shita-toki-dou-taiou-suru-no-ga-yoi-desu-ka/answers/138690629?ch=10&share=e920d3fd&srid=54pHj)。

### Misc
- [puma_worker_killer](https://github.com/schneems/puma_worker_killer) Automatically restart Puma cluster workers based on max RAM available (Before you use this gem, know that it is dangerous.)