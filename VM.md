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
    - sudo service php5-fpm restart
    - sudo shutdown -P now
    - chmod 644 application/modules/mycoursepark/views/scripts/mylearningprofileajax/location-edit.phtml
    - fab localvm setup_sphinx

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

## switched to a wrong branch and can't switch back to master
    (error: unable to unlink old '.gitignore' (Permission denied)
    (error: unable to unlink old '.gitmodules' (Permission denied))
    - sudo chown -R vagrant:www-data .
    - git stash
    - try git checkout master
    - remove un-existing files if needed
    - git checkout master

## update_vm
    - update_vm
    - sudo chmod -R 777 /vagrant/application/config/site/
    - (change the env.php)

## first time to update_vm
    - mkdir -p /vagrant/vendor/puppet/files/dev/home/.ssh
    - cp ~/.ssh/id_rsa /vagrant/vendor/puppet/files/dev/home/.ssh/id_rsa
    - cp ~/.ssh/config /vagrant/vendor/puppet/files/dev/home/.ssh/config
    - update_vm
    - sudo chmod -R 777 /vagrant/application/config/site/
    - sudo service php5-fpm restart
    - ls -la config/site
    - chmod a-x config/site/.gitignore
    - vi /etc/php5/cli/conf.d/sqlite3.ini (comment out extension=sqlite3.so)
    - vi /etc/php5/cli/conf.d/pdo_pgsql.ini (comment out extension=pdo_pgsql.so)
    - vi /etc/php5/cli/conf.d/pdo_sqlite.in (comment out extension=pdo_sqlite.so)
