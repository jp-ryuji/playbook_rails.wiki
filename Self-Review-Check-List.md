This check list is supposed to be used on implementation.
Also it could be copied and pasted in the description on a Pull Request.
The list should be customized for your team's needs. So you don't need to use all of them.
The goal of this is to help developers write **readable, maintainable and performant code**.

> Anyone can write code a computer can understand, but professional developers write code *humans* can understand.
>
> Clean code is a reader-focused development style that produces software that's easy to write, read and maintain.

### Prerequisites
- [ ] Don't use concern.
- [ ] Don't use helpers unless it's really needed.

### Manners
- [ ] PR doesn't include unrelated changes? (1 PR should do 1 thing)
- [ ] Follow [the coding style guides](https://github.com/jp-ryuji/playbook/wiki/Coding-Style-Guide)?
  > You should use linters, such as rubocop for Ruby and ESLint for JS.
- [ ] Did you check the code on github yourself before asking for review?
- [ ] No [`No newline at end of file`](https://stackoverflow.com/questions/5813311/no-newline-at-end-of-file) warning on github?
- [ ] Did you check the code works properly yourself (on the browser if needed)?
- [ ] Does the code meet the requirements?
- [ ] Are the commits rebased (squashed) for the reviewers to understand the changes easily?
- [ ] No test (spec) errors?
- [ ] Correct every feedback you got?
  > You should correct not only the line where you've got feedback, but also the same/similar code in other lines. 
- [ ] No unnecessary comment?
  > Code should be clear enough without comments. But you can write comments when needed.
- [ ] Write annotation comments where necessary? (such as `TODO` / `NOTE` / `FIXME` / `OPTIMIZE`)

### Documents
- [ ] Did you leave notes on `README`, under `docs` or `wiki` about what other developers should know.

### General
- [ ] Are variable and method names self-explaining?
  > There are only two hard things in Computer Science: 
  > `cache invalidation` and `naming things`.
  > -- Phil Karlton
- [ ] Are the scope of variables appropriate? (e.g. local variable, instance variable, class instance variable)
  > Bear in mind that class instance variables are not thread safe.
- [ ] Does the code follow [SOLID](https://ja.wikipedia.org/wiki/SOLID)?
  - [Reference articles (Japanese and English)](https://techracho.bpsinc.jp/hachi8833/2018_03_27/54130)
- [ ] No code duplication? (Or comply with [rule of three](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming))?)
  - [This article](https://www.sandimetz.com/blog/2016/1/20/the-wrong-abstraction) might help you think when you refactor your code. 
- [ ] No [magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming))?
- [ ] Comply with [YAGNI](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it)?
- [ ] Use [transaction](http://api.rubyonrails.org/classes/ActiveRecord/Transactions/ClassMethods.html) properly? 
  > Make sure if you want to create/change the records atomically.
- [ ] Make methods private appropriately?
  > If there're lots of private methods, it's a sign to extract them to a class. (See an [example](https://github.com/jp-ryuji/twitter_clone_ruby/blob/master/app/data_uploaders/users_csv_importer.rb#L23). You can also extract a totally new class instead of creating a class in the existing class.)

### Tests
- [ ] Write tests (models / requests / system) where necessary? Write tests, but try not to write unnecessary tests. See below.
  - [TDD再考 (Reconsider TDD)](https://ubiteku.oinker.me/2015/07/21/tdd-is-dead-long-live-testing/) 
    > There're eight articles. They're Japanese articles, but there're links to the English articles.
  - Private methods
    - You don't need to write unit tests for private methods. But if there're many private methods, that might be against SRP. Then you should think of creating a new class.

### Tables
- [ ] Add indexes to foreign keys?
- [ ] Add indexes on columns that are used for sql `WHERE` clauses?
- [ ] Add unique indexes where necessary? (Bear in mind that the unique validation provided by Rails doesn't work perfectly)
- [ ] Add composite indexes (unique index) on columns where needed in intermediate tables?
  ```ruby
  e.g. add_index :job_categories, [:job_id, :category_id], unique: true
  ```
- [ ] Add constraints, such as `null: false`, `default: <something>`, where necessary?

### Models (including Queries)
- [ ] Add validation, such as `uniqueness` and `presence`, where necessary? (Database error, which shouldn't be shown to users, is shown if there's database constraint only without validation by Rails) 
- [ ] No [N + 1 queries](https://semaphoreci.com/blog/2017/08/09/faster-rails-eliminating-n-plus-one-queries.html)? 
  - Normally bullet detects them, but it doesn't in some cases. So you should check the log, e.g. `tail -f log/development.log`.
  - Sometimes bullet detects them wrongly. So make sure if there're actually inefficient queries. If not, think of adding [whitelist](https://github.com/flyerhzm/bullet#whitelist).
- [ ] Not fat model? (If it is, think of moving the logic to a class as mentioned at the followings)
  - [7 Patterns to Refactor Fat ActiveRecord Models](https://codeclimate.com/blog/7-ways-to-decompose-fat-activerecord-models/)
    - [肥大化したActiveRecordモデルをリファクタリングする7つの方法 (Japanese version of the link above)](https://techracho.bpsinc.jp/hachi8833/2013_11_19/14738)
  - [7 Design Patterns to Refactor MVC Components in Rails](https://www.sitepoint.com/7-design-patterns-to-refactor-mvc-components-in-rails/)
  - [Essential RubyOnRails patterns — part 1: Service Objects](https://medium.com/selleo/essential-rubyonrails-patterns-part-1-service-objects-1af9f9573ca1)
    - [Railsで重要なパターンpart 1: Service Object (Japanese version of the link above)](https://techracho.bpsinc.jp/hachi8833/2017_10_16/46482)
  - [Example of Form Object](https://webuild.envato.com/blog/creating-form-objects-with-activemodel-and-virtus/)
- [ ] Use `find_each` or `find_in_batches` where necessary?
- [ ] Add `inverse_of` in intermediate tables as follows?
  ```ruby
  class Appointment < ApplicationRecord
    belongs_to :physician, inverse_of: :appointments
    belongs_to :patient, inverse_of: :appointments
  end
  ```
- [ ] No view related logic in models?
- [ ] Use bulk insert with [activerecord-insert](https://github.com/zdennis/activerecord-import) when there're lots of insert at once? Bulk insert is built in on Rails6.
  > Because inserting a record one by one brings high load against the database.
- [ ] Create a method chainable class method/scope? (ref: https://techracho.bpsinc.jp/hachi8833/2020_08_13/92483)
```ruby
    @posts =
      Post
        .where(params.permit(:name))
        .by_user(params[:user_id])
        .with_comments(params[:show_comments])
        .with_tags(params[:tags])

# In the class Post
  def self.with_comments(comments)
    return all unless comments
    includes(:comments)
  end
```

### Controllers
- [ ] Not fat controller? (No Logic in controller?)
- [ ] Organized appropriately?
  - [How DHH Organizes His Rails Controllers](http://jeromedalbert.com/how-dhh-organizes-his-rails-controllers/)
  - [DHHはどのようにRailsのコントローラを書くのか (Japanese version of the link above)](https://postd.cc/how-dhh-organizes-his-rails-controllers/)

### Securities (mainly secured in controllers including API)
- [ ] Can only permitted users (e.g. `current_user` and/or `admin`) do CRUD operations to their possessions?
  > Say there're user A and B. A shouldn't be able to destroy B's stuff.
- [ ] When accessing secret information, is login required and the content encrypted?
- [ ] CSRF, XSS, etc

### Views / Helpers
- [ ] No complex logic in views and helpers? (If there is, think of moving the code to Decorators (e.g. [draper](https://github.com/drapergem/draper)) or [View Objects](https://codeclimate.com/blog/7-ways-to-decompose-fat-activerecord-models/))

### Avoid Bad Parts
- [ ] Avoid `accepts_nested_attributes_for`? ([see](https://github.com/rails/rails/pull/26976#discussion_r87855694))

### APIs (REST APIs)
- [ ] Do they have versioned namespaces, such as `v1`?
- [ ] Does the routing follow the theory regarding CRUD, Verbs, and Actions?
  - [English](https://guides.rubyonrails.org/routing.html#crud-verbs-and-actions)
  - [Japanese](https://railsguides.jp/routing.html#crud%E3%80%81%E5%8B%95%E8%A9%9E%E3%80%81%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3)
- [ ] Does a GET endpoint Read only? (No Side effect (CUD from CRUD) on GET)?
- [ ] Use cache (conditional get and/or middleware such as Redis) properly?
- [ ] Did you write documents of APIs? (You can use Swagger or something)

### Graphql
- [ ] Resolvers shouldn't have logic. If they have, move the logic to somewhere else.

### JavaScript
> Never use ES5 and CoffeeScript for a new project.
- [ ] Uglified and minified?
- [ ] Extract classes appropriately? (ES 2015 or later) (Here's an [example](https://github.com/jp-ryuji/twitter_clone_ruby/tree/master/app/javascript/packs), but it's not certain that this is best.)
- [ ] No unnecessary client side validation?
  > The client side validation by JS is useful for better UX and/or decreasing the traffic to the server. But bear in mind that you have to write extra code. So you shouldn't do that unless it's really required. You should write validation on the database (where the data is stored) and model level (to show appropriate error messages). Most of the time, that is enough.

### ENV
> ENV is a simple key/value store. All values are converted to strings. Nested configuration structures are not supported.

---

#### Some tips to improve the code quality with less effort
- Reviewing code each other among junior developers. Then, asking a senior developer for review.
- Sharing review feedback among developers everyday. (Then you can learn very quickly!!)
- Writing down review feedback on a spreadsheet or something and share them to other developers. (Then you're respected from other developers and your bosses!!)

#### References
- [Sandi Metz' Rules For Developers](https://robots.thoughtbot.com/sandi-metz-rules-for-developers)

#### Misc.
- Consider using uuid as id (rails 5.0 or after)
  - [easy with PostgreSQL](https://techracho.bpsinc.jp/hachi8833/2018_01_04/50565)

#### id_tokenカラムの運用ルールについて
- 外部キー以外で、`_id`という名前は使用しない。
  - Rails の外部キーと被ることがある。開発者も、そうであることを予期（期待）するのが自然。値としても integer または bigint を期待する。
- `_id`を使いたい場合 （外部サービスなどで提供されるキーで string のもの。例えば、`stripe_customer_id`や`transaction_id`など） は、 `id_token`または`xx_id_token`とする 。
  - 例： `transaction_id` → `transaction_id_token`
  - 例： StripeCustomerクラスに`stripe_customer_id`を追加したいと思った時は、`id_token`（unique）とする。
- `id_token` or `xxx_id_token`自体が馴染みのある名称ではないので、そのクラスの中で一意に識別できるキーという共通認識を持つ必要がある。
- リポジトリ全体でルールが統一されていないと効果が半減（または混乱の元？）する。