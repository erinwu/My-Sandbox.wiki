## Scheduled 

    - in the code, add error_log('Erin test');
        return;
    - can be viewed in tail -f /var/log/nginx/error.log
    
    - to run (under ~/sites/coursepark)
        worker/execute.php Scheduled-NonActivatedUsers
        worker/execute.php Scheduled-NonActivatedUsers --now
        worker/execute.php Scheduled-NonActivatedUsers --APP_ENV local
        /var/www/coursepark/worker/execute.php Corrector-MissedCompletedCertificationStatuses
        worker/execute.php Scheduled-ArchiveSignals --data "{\"offsetId\": 1000}"
    - to check for log
        tail -f logs/worker.log
    
## Create a cron task

    1. change where emails go in your localconfig 
    mailconfig:
        transport: 'file'
        filepath: '<?php echo $__config_basePath; ?>/logs/emails'

##Restart beanstalk

    sudo /etc/init.d/beanstalkd stop
    sudo /etc/init.d/beanstalkd start
    (if fails, try 'sudo killall beanstalkd' first)

    2. create a writable 'emails' directory in the coursepark/logs folder
    mkdir –m 777 emails

    3. run script cygwin
    ./LearningNetworkInvite.php invitereminder

##Clearqueue

    sudo stop cp-worker
    worker/clearqueue.php --APP_ENV local
    sudo start cp-worker

##Set up a cron task on Production

    https://bitbucket.org/coursepark/puppet/commits/e071632d3c7da0d90d2f835fd3c970c5aa3c414c
    vendor/puppet/modules/coursepark/manifests/roles/search.pp