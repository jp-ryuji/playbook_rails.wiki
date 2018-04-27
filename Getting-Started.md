### Tutorial
You can learn RoR quickly. The online version is free.
> ministest and fixtures are used in RailsTutorial, but rspec and factory_bot are more widely used (and we use them). So you don't need to study minitest and fixtures. But please learn the concept for testing.
* https://www.railstutorial.org (English version)
* https://railstutorial.jp/ (Japanese version)

You can know more in details with the following site. It has not been updated for a while and some content is out of date. But it's still worth to take a look.
* http://railscasts.com

### References
> You should read through the document.
* http://guides.rubyonrails.org

### Books / Web Sites
* Ruby
  * [The Ruby Programming Language (English version)](https://www.amazon.co.jp/Ruby-Programming-Language-David-Flanagan/dp/0596516177)
  * [プログラミング言語Ruby (Japanese version)](https://www.amazon.co.jp/dp/toc/4873113946/ref=dp_toc?_encoding=UTF8&n=465392)
* OOP
  * [Practical Object-Oriented Design in Ruby: An Agile Primer (English version)](https://www.amazon.co.jp/Practical-Object-Oriented-Design-Ruby-Addison-Wesley/dp/0321721330)
  * [オブジェクト指向設計実践ガイド (Japanese version)](https://www.amazon.co.jp/%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E6%8C%87%E5%90%91%E8%A8%AD%E8%A8%88%E5%AE%9F%E8%B7%B5%E3%82%AC%E3%82%A4%E3%83%89-%EF%BD%9ERuby%E3%81%A7%E3%82%8F%E3%81%8B%E3%82%8B-%E9%80%B2%E5%8C%96%E3%81%97%E3%81%A4%E3%81%A5%E3%81%91%E3%82%8B%E6%9F%94%E8%BB%9F%E3%81%AA%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%82%B2%E3%81%A6%E6%96%B9-Sandi-Metz-ebook/dp/B01L8SEVYI/ref=sr_1_1?s=english-books&ie=UTF8&qid=1514173595&sr=8-1&keywords=%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E6%8C%87%E5%90%91%E8%A8%AD%E8%A8%88%E5%AE%9F%E8%B7%B5%E3%82%AC%E3%82%A4%E3%83%89)
* Meta Programming
  * [Meta Programming Ruby](https://pragprog.com/book/ppmetr2/metaprogramming-ruby-2)
  * [Meta Programming Ruby (Japanese)](https://www.amazon.co.jp/%E3%83%A1%E3%82%BF%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0Ruby-%E7%AC%AC2%E7%89%88-Paolo-Perrotta/dp/4873117437)
* Refactoring
  * [7 Patterns to Refactor Fat ActiveRecord Models](http://blog.codeclimate.com/blog/2012/10/17/7-ways-to-decompose-fat-activerecord-models/)
  * [Refactoring: Ruby Edition: Ruby Edition (English version)](https://www.amazon.co.jp/Refactoring-Ruby-Addison-Wesley-Professional-ebook/dp/B002TIOYWG/ref=sr_1_cc_1?s=aps&ie=UTF8&qid=1514173713&sr=1-1-catcorr&keywords=Refactoring%3A+Ruby+Edition%3A+Ruby+Edition)
  * [リファクタリング:Rubyエディション (Japanese version)](https://www.amazon.co.jp/%E3%83%AA%E3%83%95%E3%82%A1%E3%82%AF%E3%82%BF%E3%83%AA%E3%83%B3%E3%82%B0-Ruby%E3%82%A8%E3%83%87%E3%82%A3%E3%82%B7%E3%83%A7%E3%83%B3-Jay-Fields/dp/4048678841)
* Design Patterns (not really recommended)
  * [Design Patterns in Ruby (English version)](https://www.amazon.co.jp/Design-Patterns-Ruby-Addison-Wesley-Professional-ebook/dp/B004YW6M6G/ref=sr_1_1?s=digital-text&ie=UTF8&qid=1514173764&sr=1-1&keywords=Ruby+design+pattern)
  * [Rubyによるデザインパターン (Japanese version)](
  https://www.amazon.co.jp/Ruby%E3%81%AB%E3%82%88%E3%82%8B%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3-Russ-Olsen/dp/4894712857/ref=sr_1_1?s=digital-text&ie=UTF8&qid=1514173729&sr=8-1&keywords=Ruby%E3%81%AB%E3%82%88%E3%82%8B%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

### Gems
You can see which gem is popular, well maintained, etc.
* https://www.ruby-toolbox.com
* https://ruby.libhunt.com/
* https://github.com/hothero/awesome-rails-gem

There’re some options (gems) that are better than the default ones (But they can change as the time passes by).
* Database
  * `Postgresql` (or `MySQL`) instead of `sqlite`, obviously.
    > `Postgresql` is more widely used and preferred in the Rails world. (See: [Rails survey](http://rails-hosting.com/))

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
  * [`minimagick`](https://github.com/minimagick/minimagick) (Don’t use rmagick since it’s notorious for memory-leak)
  * [`fog-aws`](https://github.com/fog/fog-aws) (or AWS official gem, [`aws-sdk-s3`](https://github.com/aws/aws-sdk-ruby))
    > Don't use aws-sdk if not needed. You can use aws-sdk-s3 though.
* configuration
  * [`config`](https://github.com/railsconfig/config)
  * [`dotenv-rails`](https://github.com/bkeepers/dotenv)
* API
  * [`active_model_serializers`](https://github.com/rails-api/active_model_serializers) ([`fast_jsonapi`](https://github.com/Netflix/fast_jsonapi) also can be an option. It's faster.)
  * [`jwt`](https://github.com/jwt/ruby-jwt)

### TDD
* If you're not used to writing tests and unconfident of design (where to put each feature), try TDD. It might help. 

### References For SaaS
* https://12factor.net/ （English）
* https://12factor.net/ja/ （Japanese）

### Deployment Environment
* heroku
  * Using it for a long time is not recommended. But it works for quick deployment.