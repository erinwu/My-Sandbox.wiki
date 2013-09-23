* latest Fab commands
    - fab localvm clone_latest
    - fab localvm reset_database
    - fab localvm migrate
    - fab localvm build_translations

* sphinx
    - sudo searchd -c /etc/sphinxsearch/sphinx.conf
    - sudo /usr/bin/indexer --all --rotate --config /etc/sphinxsearch/sphinx.conf

* To deploy the application to staging 

    - get appropriate dome9 leases
    - migrate database
    - execute: fab build publish:label=unstable sethosts:staging/app deploy
    - (Package versions are automatically incremented and PHP is automatically restarted once the code is in place.)

* To run a task on all production web servers

    - fab sethosts:production/web taskname