## DB
    - docker run --name bln-form-manager-postgres -p 1234:5432 -e POSTGRES_USER=bdq -e POSTGRES_PASSWORD=bdq -d postgres:9.5
    - .env DATABASE_URL=bdq://bdq:bdq@localhost:1234/bdq
    - npm run load:database
    - npm run load:fixtures

## Commands
    - npm run load:database
    - npm run load:fixtures
    - npm run start
    - npm run start:watch
    - npm run lint -- --fix
    - npm run build:docs should run without error
    - npm run build:docs:preview should launch browser with docs
    - npm run build:docs:watch
    - scripts/dredd.sh

## Notes
    - https://jwt.io/
    - curl http://localhost:3040/api/user-forms/10000
    - move a service to helper: https://bitbucket.org/coursepark/bln-form-manager/pull-requests/278/move-user-creation-logic-into-helper/diff
    