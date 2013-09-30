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
