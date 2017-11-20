## add a new message
    - in bln-message-queue-topology repo
        - src / schema / message-queue / user-type.schema.json
        - src / schema / message-queue / user-types.schema.jsos
        - src / topology / exchanges / user.js
        - src / topology / queues / user.js

## Check a list of the waiting-for-processing messages and messages already be processed
    -  rabbitmq.bluedrop.dev:15672 (bln-rabbit)

## When working on local without internet
    - https://bitbucket.org/coursepark/bln-message-queue-topology/pull-requests/
    - npm run server
    - replace v2 .env those lines