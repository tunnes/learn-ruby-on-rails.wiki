**Ruby Bundler**  
The bundler is an gem to manage the gem dependencies, like cabal in haskell, 
npm in javascript or composer in PHP. In the Jackson Pires course's we learn to use the bundler with Gemfile this file contains all the gems installed in projects and helps the bundler to manage this gems.
````ruby
# The remote gems repository:
source 'https://rubygems.org'

# The gems used in project:
gem '<gem-name>', '=<gem-version>'
```` 
With this `Gemfile` is just run the command `bundler install` this install all gems in your `Gemfile`

**Gem Versions**  
Gems uses semver (Semantic Versions) to versionalize, so when we define the gem versions in the `Gemfile`
we can set the follow options, to turn more secure the updates an others:  
`gem '<gem-name>', '=1.0.0'` :: To exactily version of the gem.  
`gem '<gem-name>', '=>1.0.0'` :: From 1.0.0 or greater.  
`gem '<gem-name>', '~>1.0.0'` :: This varies the limit of greater, when `x.x.x` the max version to update is `x.9.9`
