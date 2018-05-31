### Install Ruby and Rails

> NOTE: 
>
> - This document is for Mac.
>
>   If you use windows, use Windows Subsystem for Linux. See below.
>
>   (English) https://gorails.com/setup/windows/10
> 
>   (Japanese) https://qiita.com/Aruneko/items/c79810b0b015bebf30bb
> 
> - You can skip this if you have already set up Rails development environment on your local.

* [Install brew](https://brew.sh/index_ja.html)

* Install ruby-build and rbenv
  ```
  $ brew install ruby-build
  $ brew install rbenv
  ```

* Add the following settings to `.zshenv` (`.bash_profile` for bash) in accordance with the install log.
  ```
  export PATH="$HOME/.rbenv/bin:$PATH"
  if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi
  ```

* Check the available versions of ruby
  ```
  $ rbenv install -l
  ```

* Install readline
  ```
  $ RUBY_CONFIGURE_OPTS="--with-readline-dir=$(brew --prefix readline)"
  ```
  > The Japanese characters are garbled without this. （これがないと、rails console で日本語入力が化ける）
  >  
  > ref: http://thr3a.hatenablog.com/entry/20160828/1472324261

* Install ruby （The version can be changed. It should be 2.5.1 as of 2018/4/11）
  ```
  $ MAKE_OPTS="-j 4" rbenv install 2.5.1
  ```
  > MAKE_OPTS="-j 4" is for parallel compile.

* Set the ruby version
  ```
  $ rbenv global 2.5.1
  $ rbenv versions
    system
  * 2.5.1
  ```

* Install bundler
  ```
  $ gem install bundler
  ```

* Install rails
  ```
  $ gem install rails
  ```

***

### Create a Rails app
  ```
  $ app_name='<your_app_name>'

  $ database='mysql'
  # or
  $ database='postgresql'
  ## postgresql is more common with Rails.

  $ rails_version='5.2.0'
  ## The version depends on the project.

  $ rails _${rails_version}_ new ${app_name} --database=${database} --skip-bundle --skip-test
  ## --skip-test is for not installing minitest because we use rspec  

  $ cd ${app_name}

  $ git init

  $ git commit --allow-empty -m "Initial commit"
  ## This is not mandatory.

  $ git add .

  $ git commit -m 'Add default rails'
  ```
***

### Set up initial settings and useful gems
> There're notes on some of the PRs ([example](https://github.com/jp-ryuji/setup_rails/pull/5)). Read them carefully.

  * [PR with setup_* in the setup_rails repository](https://github.com/jp-ryuji/setup_rails/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclosed+setup)
    - [ ] [Set up .ruby-version](https://github.com/jp-ryuji/setup_rails/pull/1)
    - [ ] [Set up slim](https://github.com/jp-ryuji/setup_rails/pull/4)
    - [ ] [Set up rspec and factory bot](https://github.com/jp-ryuji/setup_rails/pull/5)
    - [ ] [Set up capybara](https://github.com/jp-ryuji/setup_rails/pull/6)
    - [ ] [Set up bullet](https://github.com/jp-ryuji/setup_rails/pull/7)
  * [PR with setup_* in the twitter_clone_ruby repository](https://github.com/jp-ryuji/twitter_clone_ruby/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclosed+setup)
    - [ ] [Set up rubocop and overcommit](https://github.com/jp-ryuji/twitter_clone_ruby/pull/10)
    - [ ] [Set up webpacker](https://github.com/jp-ryuji/twitter_clone_ruby/pull/14)
    - [ ] [Set up scss lint](https://github.com/jp-ryuji/twitter_clone_ruby/pull/19)
    - [ ] [Set up slim lint](https://github.com/jp-ryuji/twitter_clone_ruby/pull/20)
    - [ ] [Set up eslint](https://github.com/jp-ryuji/twitter_clone_ruby/pull/21)
    - [ ] [Set up bundler audit](https://github.com/jp-ryuji/twitter_clone_ruby/pull/25)
    - [ ] [Set up brakeman](https://github.com/jp-ryuji/twitter_clone_ruby/pull/26)

The followings are especially important/useful.

- [rspec](https://github.com/rspec/rspec) and [factory_bot](https://github.com/thoughtbot/factory_bot)
- [capybara](https://github.com/teamcapybara/capybara)
- [bullet](https://github.com/flyerhzm/bullet)
- [rubocop](https://github.com/bbatsov/rubocop)
- [slim_lint](https://github.com/sds/slim-lint)
- [scss-lint](https://github.com/brigade/scss-lint)
- [eslint](https://eslint.org/)
- [brakeman](https://github.com/presidentbeef/brakeman)
- [bundler-audit](https://github.com/rubysec/bundler-audit)
- [overcommit](https://github.com/brigade/overcommit)
- [ridegepole](https://github.com/winebarrel/ridgepole)
  - Don't modify the existing migration files. If you want to do so, use the gem.
- [rack-mini-profiler](https://github.com/MiniProfiler/rack-mini-profiler)
- [rails_best_practices](https://github.com/flyerhzm/rails_best_practices) a code metric tool for rails projects
- [sandi_meter](https://github.com/makaroni4/sandi_meter) Static analysis tool for checking Ruby code for Sandi Metz' rules
- [rubycritic](https://github.com/whitesmith/rubycritic) A Ruby code quality reporter
  > It wraps around three static analysis gems - Reek (ruby code smells), Flay (code duplication detection) and Flog (ABC metrics).

***

### Caution when you think of using gem
* When you think of using gem, check the followings.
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