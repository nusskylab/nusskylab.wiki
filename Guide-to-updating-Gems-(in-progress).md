This guide aims to help new contributors get started with safely updating the RubyGems for nusskylab. This workflow to updating gems might not perfect as it is in progress and we are still learning too, but this is what we have for now.

## Important resources

In order to update the Gemfiles with the least pain, it is recommended for you to first look through the documentation for Vagrant and Bundler before trying to update your gems. Here are the documentation and best practices for reference:

- [Vagrant documentation](https://www.vagrantup.com/docs/)
- [Bundler documentation](https://bundler.io/docs.html)
- [RubyGem documentation](https://guides.rubygems.org/)
- [Gemfile best practices](https://depfu.com/blog/2017/01/18/bundler-and-gemfile-best-practices)

## Procedure for the following of Rails dependencies

1. Update Gems individually in the vagrant machine
    1. Update the Gemfile using bundler
    1. Update Gemfile.lock using bundler
    1. Run RSpec tests in development 
    1. Dogfooding the app

1. Copying the changes made to your local repo
    - For Mac users
        - With Ruby built-in into the Mac, Mac users have the luxury of installing bundler and their dependencies into their local environments and updating the local repo by just making the changes by running ``` bundle lock --update gem name ``` and committing the changes
        - Take note to only update the gem you have installed, do not commit any other changes in other gems.
    - For Non-Mac users
        - Unfortunately, this has not been tested, but you could potentially try a two-way rsync but with some performance penalties
        - [How to enable two-way folder sync in Vagrant with VirtualBox?](https://stackoverflow.com/questions/34448717/how-to-enable-two-way-folder-sync-in-vagrant-with-virtualbox)
        - We know that this is much harder for non-Mac users, but there's no good way around it

1. Committing and pushing changes to GitHub

## Things to take note of
- Vagrant rsync is one way
    - [Vagrant rsync documentation](https://www.vagrantup.com/docs/synced-folders/rsync.html)
- Updating Gemfile vs updating Gemfile.lock 
    - [What is the difference between Gemfile and Gemfile.lock in Ruby on Rails](https://stackoverflow.com/questions/6927442/what-is-the-difference-between-gemfile-and-gemfile-lock-in-ruby-on-rails)
- A safe way to update Gems (as recommended by Bundler)
    - Update gems one at a time
    - Regression testing
    - Fixing a gem that messed up your build
        - You'll also need to remove the gem from your Gemfile. Check your Gemfile.lock as well to see what dependencies the gem had. Of course, if you referenced the gem anywhere in your app you'll need to remove those references as well.