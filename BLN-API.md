## Commands
    -  grunt server
    -  grunt docs
    -  npm test # run all tests except for dev/ and db/
    -  npm test:all # run all tests
    -  npm run test:routes # only route tests
    -  npm run test:services # only run service tests
    -  npm run test:miscellaneous # run all other tests
    -  node_modules/.bin/grunt test:windows
    -  grunt hint
    -  grunt exec:version
    -  grunt e exec:test:0.50:0.51
    -  console.log(new Error('').stack);
    -  grunt clock
    -  grunt e load-fixture:server will clear and setup your database with the demo server fixture data
    -  grunt e load-fixture:schema will clear and setup your database with only the app schema (no data)
    -  grunt e load-fixture:teardown will completely clear your database of both data and schema
    -  grunt tabs4life

## DB Commands
    - grunt e migrate:schema:make:YOUR_NEW_MIGRATION_NAME_HERE
    - grunt e migrate:data:make:YOUR_NEW_MIGRATION_NAME_HERE
    - grunt e migrate:schema:latest
    - grunt e migrate:data:latest
    - grunt e migrate:schema:rollback
    - grunt e load-fixture:teardown (make sure database empty)

## Rebuild ACL tables Commands
    - run `grunt server`
    - got a latest DB from staging to my local
    - run `grunt env knexmigrate:latest`
    - run `grunt e build-acl`
    - [rebuild acl tables on staging)
    - cmd using administrator
    - `heroku login` (https://toolbelt.heroku.com/)
    - password: {API key} from https://dashboard-next.heroku.com/account
    - production: 
        - get latest code on master
        - `heroku login`
        - login: erinwu@bluedrop.com
        - password: {HEROKU_API_TOKEN} from `.env`
        - run `**WarningProductionHalted": time grunt e:bln-api build-acl**`
        - run `time grunt e:staging-bln-api build-acl`
        - `heroku logout`
   
## Fixture Reload button

        - `heroku login`
        - heroku restart --app blnp-fixture-manager
        - hit reload fixture button at https://blnp-fixture-manager.herokuapp.com/

## Restart DB (computer restart)
    - start docker from window menu
    - docker login (ignore)
    - erinwu/+2digit+266/erin@coursepark.com (ignore)
    - docker run --name bln-api-db -d -p 5432:5432 coursepark/bln-api-db:9.4
    - pgadmin blnapi/blnapi
    - docker ps (to see which dockers are running)
    - docker rm bln-api-redis
    - docker run --name bln-api-redis -p 6379:6379 -d redis
    - docker rm $(docker ps -a -q) (delete all containers)
    - docker rmi coursepark/bln-api-db (delete all images)
    - in virtualBox, right-click on the VM, Stop it and remove it (computer restart required to release the docker IP) (get rid of everything; postgres logs)
    - docker logs 8ebd1b0d1749 (check logs)

## Redis DB (run first time)
    - run `boot2docker ip` on BAPI window to get DB host ip
    - docker run --name bln-api-redis -p 6379:6379 redis
    - docker rm bln-api-redis

## Remove/delete docker container
    - docker rm -f {container name}  (get it from docker ps)

## NPM & Bower Commands 
    - npm install
    - npm install --loglevel verbose
    - npm install --msvs-version=2010
    - npm update
    - npm cache clean
    - node_modules/.bin/bower install

## Testing using Production data
    - grunt server on bln-api and bln-web
    - run down.sql (to clear up everything if any)
    - clone DB to local
    - 
        update organization set key='blue-yonder-inc' where id=100;
        update "user" set confirmed=true;
        update "userPassword" set password='$2a$10$YyuEDDp69mmgXmgiVfV9gezJm3lAhb8gs/ly7weeOM8fz8FWB/.I.';
    - 
        select workspace.id, product.id, product.name, class.id, class.name, * 
        from "workspace"
        join product on product.id=workspace."productId"
        join class on class.id=workspace."classId"
        order by workspace.id desc{code}
    - grunt e build-acl ; to rebuild ACL
    - grunt env knexmigrate:latest

## Testing using Demo data
    - grunt e load-fixture ; will load fixture and inserting acl

## env setting rule
    - If it's a route test that needs AWS_SECRET_ACCESS_KEY, then it needs to be set in test/routes/env.js
    - If it's NOT a route test, then that test needs to set AWS_SECRET_ACCESS_KEY itself and unset it after the test

# disable QC nightly DB refresh
    - https://dashboard.heroku.com/apps/qc-bln-api/resources
    - Addon: Heroku Scheduler  (https://scheduler.heroku.com/dashboard)
    - Click Edit
    - comment that out with "# cat package.json ..."

# manually run a QC DB refresh
    - heroku run bash --size performance-l -a qc-bln-api
    - cat package.json | grep -v aglio | grep -v ngrok > package.json2 && mv package.json2 package.json && unset NODE_ENV && npm install && grunt heroku-scale-app:qc-bln-api:0 && grunt heroku-scale-app:qc-bln-scormengine:0 && grunt heroku-db-copy:bln-api-follower:qc-bln-api && grunt heroku-scale-app:qc-bln-api:1 && grunt heroku-scale-app:qc-bln-scormengine:1 && grunt build-acl

## useful links:
    - switch to pagination - https://bitbucket.org/coursepark/bln-api/pull-requests/1719/5-blnp-4154-apply-pagination-to-api/diff
    - add a mock service in spec https://bitbucket.org/coursepark/bln-api/commits/50fa17a710be2103c3bc7f42c6bb456811999b78
    - certificate https://bitbucket.org/coursepark/bln-api/pull-requests/1058/blnp-2604-add-dreambuilder-certificate-for/diff
    - acl https://bitbucket.org/coursepark/bln-api/pull-requests/1091/blnp-2776-fix-providers-adding-class
    - user notification: https://bitbucket.org/coursepark/bln-api/pull-requests/2179
    - missing statements & program completion: https://bitbucket.org/coursepark/bln-api/pull-requests/2187/blnp-5801-create-missing-statements-for/diff
    - resource-due cron task removal: https://bitbucket.org/coursepark/bln-api/pull-requests/2230/blnp-5903-remove-taskresourceduenotifier/diff
    - webhook removal: https://bitbucket.org/coursepark/bln-api/pull-requests/2227/3-blnp-5865-remove-post-learning-records/diff

## Node install
    - (on any branch) 
    - nvm install {node_version}
    - nvm use {node_version}
    - npm prune && npm update && npm rebuild
    - subl ~/.zshrc
    - (each version of node installed through nvm has its own global node_modules, where packages like bower and grunt are installed)
    - npm install -g grunt-cli
    - npm install -g bower
    - npm install grunt-aglio@0.2.0 --loglevel verbose
    - sudo xcodebuild -license (if getting the "Agreeing to the Xcode/iOS license... error)

## run specs

    - env $(cat .database.dist.env .database.env | xargs) npm test # run all tests (~13m on my machine)
    - env $(cat .database.dist.env .database.env | xargs) npm run test:routes # only route tests
    - env $(cat .database.dist.env .database.env | xargs) npm run test:services # only run service tests
    - env $(cat .database.dist.env .database.env | xargs) npm run test:miscellaneous # run all other tests

## QC Heroku environment variables

    - https://dashboard.heroku.com/apps/qc-bln-api/settings


## other

    - res.json(_.map(rows, function (product) {return ViewProductBasic.render(product);}));
    - http://blnp-2952-staging.s3-website-us-east-1.amazonaws.com/app?organization=ctr
    - git commit -m "empty commit to trigger forgetful codeship" --allow-empty when codeship not triggered and no merge since
    - "Fatal error: connect ECONNREFUSED 127.0.0.1:8880" get the latest DB, have scorm engine up and re-run scripts
    - sudo security add-trusted-cert -d -r trustRoot -k "$HOME/Library/Keychains/login.keychain" "ssl/_.bluedrop.dev.crt"
    - FF browser certificate issue - access https://bln-api.coursepark.dev:9001/organizations/blue-yonder-inc