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

## Add a library to deface
    - bower.json: add the new library into
    - on Gruntfile.js, add the library into around line 66 (CSS if needed)
    - on ctrl, under .module(), add the library

## Customize a third-party library
    - git clone https://github.com/isteven/angular-multi-select.git
    - cd angular-multi-select (switch to the library folder on local)
    - git checkout -b allow-default-title (create a new branch)
    - cp angular-multi-select.js /c/Users/Erin/deface.coursepark.local/app/components/isteven-angular-multiselect/s (get the latest code)
    - make changes the file in deface component folder on another Git Bash window
    - cp /c/Users/Erin/deface.coursepark.local/app/components/isteven-angular-multiselect/angular-multi-select.js angular-multi-select . (copy back to library folder)
    - commit the change on library folder
    - fork the repo to coursepark project
    - git remote set-url origin https://github.com/CoursePark/angular-multi-select.git
    - git push origin angular-multi-select
    - make pull request on coursepark isteven-angular-multiselect fork
    - make pull request on isteven-angular-multiselect repo (compare to library master) (isteven:master  from CoursePark:allow-default-title)