**Ruby Bundler**

The bundler is an gem to manage the gem dependencies, like cabal in haskell, 
npm in javascript or composer in PHP. In the Jackson Pires course's we learn to use the bundler with Gemfile this file contains all the gems installed in projects and helps the bundler to manage this gems.
````ruby
# The remote gems repository:
source 'https://rubygems.org'

# The gems used in project:
gem '<gem-name>' ('<gem-version>')
```` 
With this `Gemfile` is just run the command `bundler install` this install all gems in your `Gemfile`
