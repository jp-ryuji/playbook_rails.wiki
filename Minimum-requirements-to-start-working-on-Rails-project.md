### Rails

- [Basic gem setup](https://github.com/jp-ryuji/playbook/wiki/Setup-Rails-and-Gems#setup-initial-settings-and-useful-gems)
- Database
  - constraints (not null, index)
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
  - active_record query
  - avoid N + 1
- Controller
  - understanding of fat controller (avoid it)
- View
  - decorator (draper)
- API
  - Rest API (at least one action)
- rake task

---

### Git
- git commit log 
http://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message
http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html

[Here](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) is a good reference on git commit message.
[Here](https://github.com/rails/rails/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclosed) are examples (Rails repository).

In short,
- Capitalize
- Imperative form
