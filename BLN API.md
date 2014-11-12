## Commands
    -  node_modules/.bin/grunt server
    -  node_modules/.bin/grunt docs
    -  node_modules/.bin/grunt test
    -  node_modules/.bin/grunt test:windows
    -  node_modules/.bin/grunt env coverage

## DB Commands
    - node_modules/.bin/grunt env knexmigrate:make:{nursing_add_events}
    - node_modules/.bin/grunt env knexmigrate:latest
    - node_modules/.bin/grunt env knexmigrate:rollback

## Rebuild ACL tables Commands
    - run `grunt server`
    - got a latest DB from staging to my local
    - run `node_modules/.bin/grunt env knexmigrate:latest`
    - removed 5 acl tables
    - cmd using administrator
    - `login heruko`  (https://toolbelt.heroku.com/)
    - password: {API key} from https://dashboard-next.heroku.com/account
    - run `node_modules/.bin/grunt e buildAcl`

## Restart DB (computer restart)
    - start docker from window menu
    - docker login (ignore)
    - erinwu/+266/erin@coursepark.com (ignore)
    - docker run -d -p 5432:5432 coursepark/bln-api-db
    - pgadmin blnapi/blnapi
    - docker run --name bln-api-redis -p 6379:6379 redis
    - run `boot2docker ip` on BAPI window to get DB host ip (ignore)

## NPM & Bower Commands 
    - npm install
    - npm install --msvs-version=2010
    - npm update
    - npm cache clean
    - node_modules/.bin/bower install