## Create a cron task

    1. change where emails go in your localconfig 
    mailconfig:
        transport: 'file'
        filepath: '<?php echo $__config_basePath; ?>/logs/emails'


    2. create a writable 'emails' directory in the coursepark/logs folder
    mkdir –m 777 emails

    3. run script cygwin
    ./LearningNetworkInvite.php invitereminder
