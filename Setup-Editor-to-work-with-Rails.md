# rspec 
## Sublime Text 3
- Install [Ruby​Test](https://packagecontrol.io/packages/RubyTest)
  > It says `Sublime Text 2 plugin for running ruby tests!`, but it works with `ST3`, too.
- Add the following setting from `[Preferences] -> [Package Settings] -> [RubyTest] -> [Settings - User]` on ST3.
  ```
  {
    "check_for_rvm": false,
    "check_for_rbenv": true,
    "check_for_bundler": true,
    "run_rspec_command": "rspec {relative_path}",
    "run_single_rspec_command": "rspec {relative_path}:{line_number}"
  }
  ```
- See the usage on [Ruby​Test](https://packagecontrol.io/packages/RubyTest) -> Usage
  > Here're some cheat sheet. 
  - Run single ruby test: `Command-Shift-R`
  - Run all ruby tests from current file: `Command-Shift-T`
  - Run last ruby test(s): `Command-Shift-E`

# rubocop