* run VM box and all applications in Administrator, include VM

* Edit file

    - Edit in Sublime

    - git commands in Cygwin
    - ssh -p 2222 vagrant@127.0.0.1 (vagrant)
    - cd /vagrant

    OR

    - git commands in Git Bash; open using Administrator 
    - cd ~/.ssh/aesforms

* DB [[cygwin:administrator] ssh -p 2222 vagrant@127.0.0.1]

    - cd /vagrant
    - cat db/sql/001-create_sqlite_basic_schema.sql | sqlite3 db/aesforms.db

* vagrant commands [cmd: administrator]

    - windows cmd, open using Administrator
    - cd to c:\Users\Erin\.ssh\aesforms
    - vagrant up
    - vagrant provision

* Install software when provision does not work

    - [git bash:administrator] copy id_rsa to home ssh (cp /c/Users/Erin/.ssh/id_rsa ~/.ssh)
    - [cmd:administrator] vagrant up (under the users/erin/aesforms/)
    - [cygwin:administrator] ssh -p 2222 vagrant@127.0.0.1
    - [cygwin:administrator]cd /vagrant
    - [cygwin:administrator]php composer.phar update
    - [cygwin:administrator]sudo apt-get install php5-mcrypt
    - [cygwin:administrator]sudo service apache2 restart