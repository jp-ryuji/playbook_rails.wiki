# Instal Ruby and Rails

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
> - You can skip this if you have already setup Rails development environment on your local.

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

* Install ruby （The version can be changed. It should be 2.4.3 as of 2018/2/9）
  ```
  $ MAKE_OPTS="-j 4" rbenv install 2.4.3
  ```
  > MAKE_OPTS="-j 4" is for parallel compile.

* Set the ruby version
  ```
  $ rbenv global 2.4.3
  $ rbenv versions
    system
  * 2.4.3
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

# Create a Rails app
  ```
  $ app_name='<your_app_name>'

  $ database='mysql'
  # or
  $ database='postgresql'

  $ rails_version='5.1.5'
  ## The version depends on the project.

  $ rails _${rails_version}_ new ${app_name} --database=${database} --skip-bundle --skip-test

  $ cd ${app_name}

  $ git init

  $ git commit --allow-empty -m "Initial commit"

  $ git add .

  $ git commit -m 'Add default rails'
  ```
***

# Setup initial settings and useful gems
  * [PR with setup_* in the setup_rails repository](https://github.com/jp-ryuji/setup_rails/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclosed+setup)
  * [PR with setup_* in the twitter_clone_ruby repository](https://github.com/jp-ryuji/twitter_clone_ruby/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclosed+setup)

The followings are especially important/useful.
There're notes on some of the PRs ( [example](https://github.com/jp-ryuji/setup_rails/pull/5) )
Ream them and the REAMDE on each gem ( [example](https://github.com/flyerhzm/bullet) ).
- rspec and factory_bot
- capybara
- bullet
- rubocop (slim_lint, scss_lint, eslint)
- brakeman
- bundler-audit
- overcommit