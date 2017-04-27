# Tools that we use in our CI

### [Travis CI](https://travis-ci.org/)
Run our builds after every commit/push to the `master`, `develop`, `release` branch.

All the build configuration is define in the file `.travis.yml` 

### [Coveralls](https://coveralls.io/)

A extern service for store and share the coverage reporting of our tests. 
Note: You need to active the repo on coveralls for see the coverage of all existing branchs
 
### [Saucelabs](https://saucelabs.com/)

Run the end to end tests writen with [protactor.js](http://www.protractortest.org/#/). The protactor config file  for saucelabs can be found here: `svg-animator/config/protactor.sauce.conf.js`

### [Greenkeeper](https://greenkeeper.io/#how-it-works) (Soon)
Greenkeeper observe all of the dependecies we depend on. When they get updated, the project gets a new branch with that update. Travis CI tests kick in, and greenkeepr watch them to see whether they pass.
Greenkeeper help us to keep the dependencies up to date.


# Workflow
Just merge a feature branch or push a commit to `master`, `develop`, `release` branchs.
That'll automatically run the travis build. You can know the status of your build with : 
* Travis Badge on the README
* On the Travis CI
* With a email notification send by Travis 

# Links

* [Coverage on corveralls](https://coveralls.io/github/flightwatching/svg-animator)

* [Travis builds history](https://travis-ci.org/flightwatching/svg-animator)