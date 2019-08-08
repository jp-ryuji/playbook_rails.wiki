### Ruby/Rails

> You should use linter, such as rubocop (for ruby), and eslint and prettier (for JS), to comply with the coding styles. And integrate them with your editor.
> There're Japanese version in each link.

[Ruby Styleguide](https://github.com/bbatsov/ruby-style-guide)

[Rails Styleguide](https://github.com/bbatsov/rails-style-guide)
  > Especially, you should care about [time](https://github.com/bbatsov/rails-style-guide#time).

### Rspec

[RSpec Style Guide](https://github.com/rubocop-hq/rspec-style-guide)
> This RSpec style guide outlines the recommended best practices for real-world programmers to write code that can be maintained by other real-world programmers.
- The following rules can be ignored.
  - [The One Expectation](https://github.com/reachlocal/rspec-style-guide#the-one-expectation)

[Better Specs](http://www.betterspecs.org/) ([Ja](http://www.betterspecs.org/jp/))


### JavaScript

> Use ES2015 (ES6) for a new project. Then transpile the JS code to ES5 with babel (using webpacker in Rails5). You're supposed to put the code under `app/javascript/packs/` ([example](https://github.com/jp-ryuji/twitter_clone_ruby/tree/master/app/javascript/packs)).

> Never use CoffeeScript.

> See [Awesome ESLint](https://github.com/dustinspecker/awesome-eslint), [Prettier](https://github.com/prettier/prettier) and [ESLint Watch](https://www.npmjs.com/package/eslint-watch)

> Think of using a frontend framework such as Vue.js or React.js instead of jQuery if the frontend logic is complex.

[JavaScript Styleguide (ES2015 (ES6)) by Airbnb](https://github.com/airbnb/javascript)

[JavaScript Styleguide (ES2015 (ES6)) by Airbnb (Japanese)](http://mitsuruog.github.io/javascript-style-guide/)

[JavaScript Styleguide (ES5) by Airbnb](https://github.com/airbnb/javascript/tree/es5-deprecated/es5)
