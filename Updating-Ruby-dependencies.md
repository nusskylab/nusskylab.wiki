# Guide to updating Gems (in progress)

## Important resources

In order to update the Gemfiles with the least pain, it is recommended for you to first look through the documentation for Vagrant and Bundler before trying to update your gems. Here are the resources for your reference:

- [Vagrant documentation](https://www.vagrantup.com/docs/)
- [Bundler documentation](https://bundler.io/docs.html)
- [RubyGem documentation](https://guides.rubygems.org/)

## Procedure for the following of Rails dependencies

1. A safe way to update Gems (as recommended by Bundler)
    1. Update gems one at a time
    1. Regression testing

1. Updating Gems in Vagrant machine
    1. To test safely

1. Running tests in vagrant machine
    1. Regression testing Run the rspec tests in development 
    1. Dogfooding the app

1. Updating in your local repo in your local repo
    1. Unfortunately, this is much harder for non-Mac users 
1. Updating Gemfile.lock

1. Committing and pushing changes to GitHub

# Things to take note of
- Vagrant rsync is one way
- Updating Gemfile vs updating Gemfile.lock