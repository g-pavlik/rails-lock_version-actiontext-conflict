# README

This repo is a clean rails (8.0.2.1) showcasing a bug. 
Clone it to reproduce, or follow the steps below to create it from scratch

Setup: 
``` 
gem install rails -v 8.0.2.1
rails new test_rails_8.0.2.1
cd test_rails_8.0.2.1
bin/rails action_text:install
bin/rails generate scaffold Note title:string lock_version:integer
```

Add rich_text and optimistic locking to the Note model:
https://github.com/g-pavlik/rails-lock_version-actiontext-conflict/commit/cb8fa388d2a68004af75cd4f4ac9c1e163f4b683

Add Background jobs (in my case solid_queue for simplicity)
https://github.com/g-pavlik/rails-lock_version-actiontext-conflict/commit/3b4a9afae3a9f018923a98d100448570fce43d36



