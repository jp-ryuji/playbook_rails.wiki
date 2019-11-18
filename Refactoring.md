## Principles
- Write tests first to make sure that the code works as expected.

## Useful gems
### 不要なコードを検出するのに有益なGem
- [Traceroute](https://github.com/amatsuda/traceroute) - A Rake task gem that helps you find the unused routes and controller actions for your Rails 3+ app
- [debride](https://github.com/seattlerb/debride) - Analyze code for potentially uncalled / dead methods, now with auto-removal.
- [FactoryTrace](https://github.com/djezzzl/factory_trace) - Simple tool to maintain factories and traits from FactoryBot
- [Coverband](https://github.com/danmayer/coverband) - Ruby production code coverage collection and reporting (line of code usage) 
  > Stagingや本番環境に入れて、デッドコードを検出する。

### Ruby/Rails
- [scientist](https://github.com/github/scientist) A Ruby library for carefully refactoring critical paths.
- [suture](https://github.com/testdouble/suture) A Ruby gem that helps you refactor your legacy code
- [synvert](https://github.com/xinminlabs/synvert) synvert is used to convert ruby code to better syntax.
- [traceroute](https://github.com/amatsuda/traceroute) A Rake task gem that helps you find the unused routes and controller actions for your Rails 3+ app
### CSS
- [purifycss](https://github.com/purifycss/purifycss) 
Remove unused CSS. Also works with single-page apps.
- [uncss](https://github.com/uncss/uncss) 
Remove unused styles from CSS

## References
- [Railsを責務に応じてリファクタリングするための9つのパターン](http://post.simplie.jp/posts/32)
- [Refactoring Legacy Rails Controllers](https://blog.codeship.com/refactoring-legacy-rails-controllers/)
  > The following workflow is written in the `Wrapping Up` part in the article.
  1. Wrap controller code with pending tests to gain understanding.
  2. Write out the tests. Let test failures guide you to green tests.
  3. When you have full coverage, refactor aggressively down to the models or extract plain Ruby objects.
  4. Refactor your controller integration tests into unit tests.
- [Fearlessly Refactoring Legacy Ruby](http://rubykaigi.org/2016/presentations/searls.html)
- [Refactoring Controller Methods](https://gorails.com/episodes/refactoring-controller-methods)（Very basic. Too basic, maybe.)
- [Refactoring fat model](https://github.com/jp-ryuji/playbook/wiki/Self-Review-Check-List#models-including-queries) (-> `Not fat model?`)
- [Fat Code Refactoring Techniques](https://github.com/shakacode/fat-code-refactoring-techniques)
- [Refactoring Ruby: From Subclass to Registry
](https://blog.codeminer42.com/refactoring-ruby-from-subclass-to-registry-b6fe4db58b18)