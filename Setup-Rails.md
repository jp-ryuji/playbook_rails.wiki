> NOTE: This document is for Mac.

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