# run VM box and all applications in Administrator, include VM

* Start VM [cmd: administrator]

    - windows cmd, open using Administrator
    - cd to c:\Users\Erin\aesforms
    - vagrant up
    - vagrant provision

* Install software when provision does not work

    - [cygwin:administrator] ssh -p 2222 vagrant@127.0.0.1
    - [cygwin:administrator]cd /vagrant
    - [cygwin:administrator]php composer.phar update
    OR
    - [cygwin:administrator]sudo apt-get install php5-mcrypt
    - [cygwin:administrator]sudo service apache2 restart

* Get latest files

    - git commands in Git Bash; open using Administrator 
    - cd /c/Users/Erin/aesforms
    - git pull 
    - (enter passphrase for id_rsa key)

* DB [[cygwin:administrator] ssh -p 2222 vagrant@127.0.0.1]

    - cd /vagrant
    - cat db/sql/001-create_sqlite_basic_schema.sql | sqlite3 db/aesforms.db

* Edit file

    - Edit in Sublime

    - git commands in Cygwin
    - ssh -p 2222 vagrant@127.0.0.1 (vagrant)
    - cd /vagrant

    OR

    - git commands in Git Bash; open using Administrator 
    - cd ~/.ssh/aesforms

* Install id_rsa key on Vagrant VM

    - [git bash:administrator] copy id_rsa to home ssh (cp /c/Users/Erin/.ssh/id_rsa ~/.ssh)
    - [cmd:administrator] vagrant up (under the users/erin/aesforms/)