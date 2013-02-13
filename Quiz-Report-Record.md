### To get the report record screen with data

1. login to https://secure.staging.coursepark.com/scormplayer/ScormEngineInterface/tools/console/console-login.aspx (bdcpadmin12)
2. go to https://secure.staging.coursepark.com/scormplayer/ScormEngineInterface/tools/StatementViewer/index.aspx
3. get a registration id; user email
4. login as the user for that registration id
5. update services/ReportRecord.php getQuizReportSummary() & getLowestScoreSections(); add `$registrationId='xxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx';`
    