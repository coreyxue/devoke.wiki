###Devoke development requirements:
* Ruby version: ruby 2.0.0p648 (2015-12-16 revision 53162) [universal.x86_64-darwin15]
* Rails version: Rails 4.2.3
* Mysql Server version: 5.5.44


###Steps:
1. Download and Install [Mysql](https://dev.mysql.com/downloads/)  
   The default mysql server credential used by devoke is `root : ""`  
2. Download and Install [Ruby2](https://cache.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p648.tar.gz)  
3. Install Rails  
`gem install rails --version=4.2.3`  
4. Clone the code repository  
`git clone git@github.com:coreyxue/devoke.git`  
5. Under the devoke directory, start development server.  
`devoke> bundle install`  
`devoke> rake db:create`  
`devoke> rake db:migrate`  
`devoke> rails s`  
6. Populate database with seed data (optional)  
`devoke> rake db:seed`

