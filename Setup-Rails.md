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

* Create a Rails app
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

* Set local Ruby version
  ```
  $ rbenv local 2.4.3

  $ git add .ruby-version

  $ git commit -m 'Setup .ruby-version'
  ```

* Add `.gitignore` using gibo
  ```
  $ gibo Rails Ruby Emacs vim Linux macOS SASS SublimeText TextMate Vagrant > .gitignore
  
  $ git add .gitignore

  $ git commit -m 'Add .gitignore using gibo'

  $ echo '.envrc' >> .gitignore

  $ git add .gitignore

  $ git commit -m 'Add .envrc to .gitignore'
  ```
  > .evnrc is for direnv

* Install Gem files
  ```
  $ bundle install --path vendor/bundle

  $ git add Gemfile Gemfile.lock

  $ git commit -m 'Setup initial Gemfile'
  ```

