## Commands
    - npm run test:dredd -- --only "Learning Activities > Learning Activities > Add a learning activity"
    - npm run test:dredd -- --names
    - npm run test:unit (retain database information, run npm run test:unit -- --bail)
    - npm run generate:fixtures
    - npm run lint

    - npm run start
    - curl -X POST localhost:3030/v2/learning-activities -v]

    -  npm run build:docs:preview
    -  npm run build:docs:watch // http://localhost:1234/
    -  // DOT NOT USE unless it's intended to modify the online docs npm run publish:docs

    - npm run update:dependencies

    - DEBUG=bln:* npm run start
    - DEBUG=* npm run start
    - DEBUG=* npm -ddd run start:api

## Scheduled notification
   - ./scripts/start-scheduled-notification.sh "offering-upcoming-training-reminder-for-learner"

## Debugging

    - .tap(console.log)
    - BLN_API_BRANCH=dredd-test-error BLN_API_REMOTE_NAME=dredd-test-error npm run test  // dredd-test-error is the branch name
    - when seeing "[ERROR] Cannot update because of dirty state in database/", cd to database and do a "git checkout ."
    - when seeing "Agreeing to the Xcode/iOS license requires admin privileges, please re-run as root via sudo.", run `sudo xcodebuild -license` to agree
    - see certificate issue on browsers, access "https://bln-api-v2.bluedrop.dev:3030/v2/ping" and add the certificate
    - .after({find: (hook) => console.log(hook.result)})
    - app.feathers.service('/classes').after({find: (hook) => console.log(hook.result)});
    - see log on v2 gateway
    - const util = require('util');console.log(util.inspect(rows, false, null));

## ESLint

    - /* eslint-disable max-len */
    - /* eslint-enable max-len */

## Notes

    - switch to paginated: https://bitbucket.org/coursepark/bln-api-v2/pull-requests/582
    - type filter: https://bitbucket.org/coursepark/bln-api-v2/commits/2f4c57c5dcf400afc53627ceba28bb531e97572a?at=master
    - view: https://bitbucket.org/coursepark/bln-api-v2/commits/f186d7fb2043ff498283815b7046f8d9933c077d?at=master
    - move to internal service: https://bitbucket.org/coursepark/bln-api-v2/commits/78c03f3124fb02fcbab394873977c8fbeea91bc5

## codeship testing using a particular v1 branch
    - add the following to scripts/codeship/test.sh
        # TODO remove these once the branch is merged
        export BLN_API_BRANCH=BLNP-8289_session_table
        export BLN_API_REMOTE_NAME=BLNP-8289_session_table
