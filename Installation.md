* Download jekyll template from https://mmistakes.github.io/minimal-mistakes/
* Install Ruby from https://rubyinstaller.org/
* Download dependencies: bundle install 
* Launch website locally (in website folder): bundle exec jekyll serve --watch
* Browse: http://127.0.0.1:4000

Problem
* website doesnt auto update with message:   
    Add the following to your Gemfile to avoid polling for changes:
    gem 'wdm', '>= 0.1.0' if Gem.win_platform?
* gem install wdm
* delete Gemfile.lock
* write bundle install
* Relaunch website