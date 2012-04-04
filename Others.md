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

**restart beanstalk :**

    sudo /etc/init.d/beanstalkd stop
    sudo /etc/init.d/beanstalkd start
 
** Translate - .mo files to be updated with what is in the .po files**

    msgfmt languages/en.po -o languages/en.mo
    msgfmt languages/fr.po -o languages/fr.mo

**restart VM :**

    sudo shutdown -P now

**Naming:**

    variables with names such as $LNUsers -> would be $lnUsers: variables start with lower case always
    a class it would be like LnUser
    New words get capital