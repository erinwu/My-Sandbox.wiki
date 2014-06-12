## Commands
    - node_modules/.bin/grunt
    - node_modules/.bin/grunt jshint  -- check for JS errors
    - node_modules/.bin/grunt develop --browsers PhantomJS
    - node_modules/.bin/grunt server
    - node_modules/.bin/grunt develop
    - node_modules/.bin/grunt test:auto

## Install
    - node_modules/.bin/bower install (if not working, delete 'component' folder first)
        ( sometimes you need to enter the phrase)
    - npm install (if not working, delete 'node_modules' folder first)
    - npm outdated
    - if something strange during the build, stop grunt, Ctrl+Alt+Del and delete Node process

## Run a single test
    - change `it('should be logged in', function() {` to `iit...`

## Add a library
    - bower.json: add the new library into
    - on Gruntfile.js, add the library into around line 66 (CSS if needed)
    - on ctrl, under .module(), add the library
