## Commands
    - (remove reporting docker container)
    - docker-compose up
    - (ctrl + C)
    - (start docker container in Kitematic)
    - make <orgKey>

## Make
    - 0:00 on Production; 0:40 on QC

## Push to QC

    - git fetch && git checkout qc
    - git reset --hard origin/BLNP-xxx_branch_name
    - git commit -m "empty commit to trigger forgetful codeship" --allow-empty
    - git push origin qc --force-with-lease
    - heroku logs -a qc-bln-report -t

## Test

    - https://ctr.bluedrop.io/app-qc member userId: 18524
    - http://ctr.bluedrop.test/app/admin/reports/employer-report kelli.lambe@workplacenl.ca

# Error Logs

    - https://ca-central-1.console.aws.amazon.com/rds/home?region=ca-central-1#dbinstances:
    -  `qc-report` on search bar
    - click the db instance
    - scroll down to see the error logs

## Notes
    - pagination - https://bitbucket.org/coursepark/bln-api-v2/src/1afcc5180c463422508a841bca5d452b0ae97fab/src/sql/internal/reporting/registration-by-training-provider-attendance.sql?fileviewer=file-view-default
    - new organization - https://bitbucket.org/coursepark/bln-report/pull-requests/203