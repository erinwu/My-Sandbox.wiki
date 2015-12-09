**Comment commands**

    - tail -f logs/errorlog
    - sudo service postgresql restart
    - fab localvm clone_latest
    - fab localvm reset_database
    - fab localvm migrate
    - fab localvm migrate:migration_number=478
    - fab localvm build_translations:2petnames:sameloginId
    - sudo /etc/init.d/beanstalkd stop
    - sudo /etc/init.d/beanstalkd start
    - sudo stop cp-worker
    - worker/clearqueue.php --APP_ENV local
    - sudo start cp-worker
    - sudo service php5-fpm restart
    - fab localvm setup_sphinx
    - git submodule sync 
    - git submodule update
    - phpunit UpdateTest.php (under the folder; under vagrant)

**Run Fab/sudo commands**

    vagrant up  (enter laptop password)
    vagrant ssh
    (ignore?)ssh vagrant@192.168.72.129
    cd /vagrant
    Local DB password: bluedrop
    
** DB Scripts **

    update cp_email set confirmed=1 where email='erin@1.com'
    select u.language_id,* 
    from cp_user u
    join cp_email e on e.id=u.primary_email_id
    where email in (
        ''
    )
    select * from cp_training_area_training_area where primary_training_area_id=5080

** Log **

    http://198.61.251.81/  //check for which server
    dome 9; grant prod.www.php{:serverNum}
    ssh erin@166.78.237.44
    
    tail -f /var/log/nginx/error.log
    sudo tail -f /var/log/nginx/coursepark.error.log
    sudo tail -f /var/log/nginx/coursepark-api.error.log
    tail -f logs/doctrine.log

**Release to staging**

    - no need to switch to staging branch
    - https://bitbucket.org/coursepark/coursepark/wiki/Release_Process

**SSH to staging**

     ssh staging.coursepark.com OR ssh erin@staging.coursepark.com
    cd /var/www/staging-coursepark/
    tail -f logs/emails.log  (to check email log)
    tail -f -n 100 logs/emails.log (see the last 100 lines)
    exit (to exit from staging)

    (might be needed for the first itme connection; not sure)
    nano ~/.ssh/config
    host www.coursepark.com coursepark.com
    ForwardAgent yes
    User david
    host staging.coursepark.com dev.coursepark.com autoqa.coursepark.com sandbox.coursepark.com
    User david
    ForwardAgent yes
   
    (save and now at command line, and then in the VM)
    nano ~/.ssh/known_hosts (remove all text)    

    (to kill task)
    ps -A | grep tail
    kill −9 995
 
**SSH to dev.coursepark.com**

    ssh dev.coursepark.com
    sudo tail /var/www/dev-coursepark/logs/emails.log 

**Translate - .mo files to be updated with what is in the .po files**

    msgfmt languages/en.po -o languages/en.mo
    msgfmt languages/fr.po -o languages/fr.mo

**Restart VM:**

    sudo shutdown -P now

**Unit Tests:**

    rvm use 1.9.3

**Naming:**

    variables with names such as $LNUsers -> would be $lnUsers: variables start with lower case always
    a class it would be like LnUser
    New words get capital