* translations
    - fab localvm build_translations

* To deploy the application to staging 

    - get appropriate dome9 leases
    - migrate database
    - execute: fab build publish:label=unstable sethosts:staging/app deploy
    - (Package versions are automatically incremented and PHP is automatically restarted once the code is in place.)

* To run a task on all production web servers

    - fab sethosts:production/web taskname