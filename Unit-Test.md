## Stop unit test when first failure

    phpunit --stop-on-failure

## run only one test in a file

    phpunit --filter testCreate_success_publisherId PromoTest.php

## reinstall PHPUint
    (get the latest pear first; make sure use the new one using the new path to call pear)
    Install (run above) on both /usr/share/php/ and /usr/bin/
    :) wget http://pear.php.net/go-pear.phar
    :) php go-pear.phar
    :) pear install phpunit/PHPUnit
    :) sudo apt-get remove phpunit
    :) sudo pear channel-discover pear.phpunit.de
    :) sudo pear channel-discover pear.symfony-project.com
    :) sudo pear channel-discover components.ez.no
    :) sudo pear update-channels
    :) sudo pear upgrade-all
    :) sudo pear install --alldeps phpunit/PHPUnit
    :) sudo pear install --force --alldeps phpunit/PHPUnit

