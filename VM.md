## Commands
    - tail -f logs/errorlog
    - ./unittests.sh --exclude-group broken,campus,strikeiron --all
    - sudo /etc/init.d/beanstalkd stop
    - sudo /etc/init.d/beanstalkd start
    - sudo service postgresql restart
    - fab localvm clone:source_host=xxx.xx.xxx.xxx,source_database=coursepark,source_user=postgres
    - msgfmt languages/en.po -o languages/en.mo
    - ruby migrate_sql.rb virtualmachine
    - sudo service postgresql restart
    - sudo shutdown -P now

## update VM
    - update_vm

## copy key

    - vi ~/.ssh/id_rsa
    - copy and paste from erin/.ssh/id_rsa (windows) to ~/.ssh/id_rsa

## File Permissions

    - sudo chgrp -R www-data /vagrant
    - chown www-data logs*
    - sudo chmod -R 777 /vagrant/logs

## create a Network; map to A
    - login as another account. use the same word as login and password. Login is not vagrant@IP. Just vagrant.