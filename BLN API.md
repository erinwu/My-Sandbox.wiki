## Commands
    -  node_modules/.bin/grunt server
    -  node_modules/.bin/grunt docs
    -  node_modules/.bin/grunt test
    -  node_modules/.bin/grunt test:windows
    -  node_modules/.bin/grunt hint
    -  node_modules/.bin/grunt env coverage
    -  grunt exec:version

## DB Commands
    - node_modules/.bin/grunt env knexmigrate:make:{nursing_add_events}
    - node_modules/.bin/grunt env knexmigrate:latest
    - node_modules/.bin/grunt env knexmigrate:rollback

## Rebuild ACL tables Commands
    - run `grunt server`
    - got a latest DB from staging to my local
    - run `node_modules/.bin/grunt env knexmigrate:latest`
    - run `node_modules/.bin/grunt e buildAcl`
    - [rebuild acl tables on staging)
    - cmd using administrator
    - `heroku login` (https://toolbelt.heroku.com/)
    - password: {API key} from https://dashboard-next.heroku.com/account
   

## Restart DB (computer restart)
    - start docker from window menu
    - docker login (ignore)
    - erinwu/+2digit+266/erin@coursepark.com (ignore)
    - docker run -d -p 5432:5432 coursepark/bln-api-db (docker run --name bln-api-db -d -p 5432:5432 coursepark/bln-api-db)
    - pgadmin blnapi/blnapi
    - docker ps (to see which dockers are running)
    - docker rm bln-api-redis
    - docker run --name bln-api-redis -p 6379:6379 -d redis
   

## Redis DB (run first time)
    - run `boot2docker ip` on BAPI window to get DB host ip
    - docker run --name bln-api-redis -p 6379:6379 redis
    - docker rm bln-api-redis

## Remove/delete docker container
    - docker rm -f {container name}  (get it from docker ps)

## NPM & Bower Commands 
    - npm install
    - npm install --msvs-version=2010
    - npm update
    - npm cache clean
    - node_modules/.bin/bower install

## Testing using Production data
    - run down.sql (to clear up everything if any)
    - clone DB to local
    - update all passwords to password
    - update organization set key='blue-yonder-inc'
    - remove down.sql, remove db.raw(up) & self.populate(seed) then(s) from helpers/fixture.helper.js
    - run grunt server (bln-api for acl population)
    - grunt server (bln-web)    
    - https://bln-web.coursepark.local:8000/app/mckinsey/login