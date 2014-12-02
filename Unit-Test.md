## Stop unit test when first failure and exclude some tests

    ./unittests.sh --exclude-group external,broken
    phpunit --stop-on-failure --exclude-group broken
    phpunit -c phpunit.all.xml.dist
    phpunit file_of_test (inside test folder)

## run only one test in a file

    phpunit --filter testCreate_success_publisherId PromoTest.php

## run converage report

    cd tests/api
    phpunit --configuration phpunit.coverage.xml.dist
    fab localvm generate_coverage_report:path=api

## reinstall PHPUint

    - get the latest pear first; make sure use the new one by using the recommended path to call pear
    - install (run below) on both /usr/share/php/ and /usr/bin/
    :) wget http://pear.php.net/go-pear.phar
    :) php go-pear.phar
    :) pear install phpunit/PHPUnit
    :) sudo apt-get remove phpunit
    :) sudo pear channel-discover pear.phpunit.de
    :) sudo pear channel-discover pear.symfony.com
    :) sudo pear channel-discover pear.symfony-project.com
    :) sudo pear channel-discover components.ez.no
    :) sudo pear update-channels
    :) sudo pear upgrade-all
    :) sudo pear install --alldeps phpunit/PHPUnit
    :) sudo pear install --force --alldeps phpunit/PHPUnit

## new phpunit version
    :) ./unittests.sh --stderr