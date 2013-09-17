## update VM
    - update_vm

## copy key

    - vi ~/.ssh/id_rsa
    - copy and paste from erin/.ssh/id_rsa (windows) to ~/.ssh/id_rsa

## File Permissions

    - sudo chgrp -R www-data /vagrant
    - chown www-data logs*
    - sudo chmod -R 777 /vagrant/logs