Those who start working on a Rails project should understand the following stuff at least.

- [Coding Style Guide](https://github.com/jp-ryuji/playbook/wiki/Coding-Style-Guide)
  > Only those for Ruby and Rails are fine for a Rails project.
  >
  > You should integrate rubocop (and necessary linters) to your editor.

- [The Basics of MVC in Rails: Skinny Everything](https://www.sitepoint.com/the-basics-of-mvc-in-rails-skinny-everything/)

- [Self Review Check List](https://github.com/jp-ryuji/playbook/wiki/Self-Review-Check-List)

- [Useful Methods](https://github.com/jp-ryuji/playbook/wiki/Useful-Methods)

- [Basic gems setup](https://github.com/jp-ryuji/playbook/wiki/Set-up-Rails-and-Gems#set-up-initial-settings-and-useful-gems)

- Being able to write unit test, request test and system test ([See after 'Overall'](https://github.com/jp-ryuji/setup_rails/pull/5)) 

- Understanding of the following things (at least).
  - [Securing Rails applications](http://guides.rubyonrails.org/security.html)
  - [Active Record Associations](http://guides.rubyonrails.org/association_basics.html)
  - [Active Record Query Interface](http://guides.rubyonrails.org/active_record_querying.html)

- Take a look at the code where noted with `NOTE` in [the sample repository](https://github.com/jp-ryuji/twitter_clone_ruby#caution) and the files under the following directories.
  - [csv import/export](https://github.com/jp-ryuji/twitter_clone_ruby/tree/master/app/data_uploaders)
  - [search](https://github.com/jp-ryuji/twitter_clone_ruby/tree/master/app/forms)
  - [value object](https://github.com/jp-ryuji/twitter_clone_ruby/blob/master/app/value_objects/code.rb)

---

Some of the following stuff are some things that are not covered above (but also important as they're more basic things).

- Database
  - constraints (not null, index, unique index)
- Model
  - understanding of fat model (avoid it)
  - validation (unique, presence, regex, in, etc)
  - callback
  - scope
  - relationship
    - has_one  
    - many-to-many (has_many through)
  - class method
  - instance method
  - [Active Record Query](http://guides.rubyonrails.org/active_record_querying.html)
    - where
    - includes
    - joins
    - group_by
    - having
  - avoid N + 1
- Controller
  - understanding of fat controller (avoid it)
- View
  - decorator (draper)
- API
  - Restful API
- rake task
