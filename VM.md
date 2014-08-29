## Commands
    - tail -f logs/errorlog
    - ./unittests.sh --stderr --exclude-group broken,campus,strikeiron --all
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
    - fab localvm reindex_sphinx
    - fab localvm reset_database

## Restart windows
    - Run Boot2Docker Start from window menu
    - Login to docker using docker login (erinwu/name+3+2)
    - Run docker run -d -p 5432:5432 coursepark/bln-api-db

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
    - sudo service php5-fpm restart
    - (change the env.php)
    - 'superusers' => array(
		30700,
	),

## first time to update_vm
    - mkdir -p /vagrant/vendor/puppet/files/dev/home/.ssh
    - cp ~/.ssh/id_rsa /vagrant/vendor/puppet/files/dev/home/.ssh/id_rsa
    - cp ~/.ssh/config /vagrant/vendor/puppet/files/dev/home/.ssh/config
    - update_vm
    - sudo chown vagrant:vagrant /vagrant/application/config/site/env.php
    - sudo service php5-fpm restart
    - ls -la config/site
    - chmod a-x application/config/site/.gitignore
    - sudo vi /etc/php5/cli/conf.d/pgsql.ini (comment out extension=pdo.so by adding a ; at the beginning of the line)
    - sudo chmod 600 /home/vagrant/.ssh/config

## Send out email (.env)
    - APP_EMAIL_TRANSPORT=PICKUP
    - APP_EMAIL_TRANSPORT=SMTP