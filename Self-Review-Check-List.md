This check list is supposed to be used on implementation.
Also it could be copied and pasted as the description on a Pull Request.
The list should be customized for your team's needs. So you don't need to use all of them.
### General
  - [ ] No code duplication? (Or comply with [rule of three](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming))?)
  - [ ] No magic numbers?
  - [ ] Write annotation comments where necessary? (such as `TODO` / `NOTE` / `FIXME` / `OPTIMIZE`)
  - [ ] Features you implemented work properly (on the browser)?
  - [ ] Correct every feedback you got?
  - [ ] Comply with YAGNI?
### Tests
  - [ ] Write tests (models / requests / system) where necessary? Try not to write unnecessary tests. You should focus on the system test more. See below.
    - [TDD再考](https://ubiteku.oinker.me/2015/07/21/tdd-is-dead-long-live-testing/) 
      > There're eight articles. They're Japanese articles, but there're links to the English articles.
  - [ ] No errors with rspec?
### Tables
  - [ ] Add indexes on columns that are used for sql `WHERE` clauses?
  - [ ] Add unique indexes where necessary? (Bear in mind that the unique validation provided by rails doesn't work perfectly)
  - [ ] Add composite indexes on columns where needed in intermediate tables?
    ```ruby
    e.g. add_index :job_categories, [:job_id, :category_id], unique: true
    ```
  - [ ] Add constraints, such as `null: false`, `default: <something>`, where necessary?
### Models (including Queries)
  - [ ] Add validation where necessary?
  - [ ] No N + 1 queries? (Normally bullet detects them, but it doesn't in some cases. So you should check the log.)
  - [ ] Not fat model? (If it is, think of moving the logic to a class as mentioned at the followings)
    - [codeclimate.com](https://codeclimate.com/blog/7-ways-to-decompose-fat-activerecord-models/)
    - [techracho (Japanese version of the link above)](https://techracho.bpsinc.jp/hachi8833/2013_11_19/14738)
    - [selleo@medium](https://medium.com/selleo/essential-rubyonrails-patterns-part-1-service-objects-1af9f9573ca1)
    - [techracho (Japanese version of the link above)](https://techracho.bpsinc.jp/hachi8833/2017_10_16/46482)
    - [Example of Form Object](https://webuild.envato.com/blog/creating-form-objects-with-activemodel-and-virtus/)
  - [ ] Use `find_each` or `find_in_batches` where necessary?
  - [ ] Add `inverse_of` in intermediate tables as follows?
    ```ruby
    class Appointment < ApplicationRecord
      belongs_to :physician, inverse_of: :appointments
      belongs_to :patient, inverse_of: :appointments
    end
    ```
### Controllers / Views / Helpers
  - [ ] Not fat controller?
  - [ ] No complex logic in views and helpers? (If there is, think of moving the code to Decorators or View Objects)
### JavaScript
  - [ ] Extract classes appropriately?