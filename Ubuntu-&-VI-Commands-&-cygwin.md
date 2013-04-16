## change file mode back
    chmod 644 application/modules/mycoursepark/views/scripts/mylearningprofileajax/location-edit.phtml

## check exception error log
    typically we try to capture exceptions and write them to logs/errorlog
    depending on the version of php-fpm, that could be 
    /var/log/php5-fpm.log or /var/log/nginx/coursepark.error.log

## Edit
    s

## Command
    :

## Switch commands line and edit view
    ESC

## Quit without saving

    :q! <Return>  

## Save and Quit

    :x <Return>  

## cope and paste to cygwin
    copy: highlight the paragraph <return>
    paste: right-click on the mouse

## ubuntu - list file
    :>ls -la

## ubuntu - find file
    :>sudo find / -iname 'abc*.*'

## ubuntu - install package
    :>sudo apt-get install package_abc      (-f)
    :>sudo apt-get install {function name}

##stop a task

    :)top
     look for the PID of the task that you want to stop
    :)CTR-C
    :)kill -9 {PID number}

## change hosts file

    :) cd /etc
    :) sudo chmod hosts
    :) vi hosts
    (add IP and DNS)

## restart php

    rm application/proxies/*
    :) sudo service php5-fpm restart

## change timezone

    :) sudo dpkg-reconfigure tzdata
    Then selecte "Etc", then "UTC". Had to reboot server to take effect.