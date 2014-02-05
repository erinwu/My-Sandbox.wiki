## error log
    sudo tail -f /var/log/nginx/coursepark-api.error.log

## error code
    http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html
    https://github.com/CoursePark/coursepark/pull/2425/files

##Create a record in DB for API call security

    insert into cp_api_key
    (key,secret,identity_id,type,label)
    values ('2b1248363104f017ae8a540814cbf3f8', 'e9b8feff6cb5b64d455dbe36d6e5acb1',765,'learning_network','CNA Learning Network' )

##Trigger API call (Get)

    curl "http://secure.coursepark.local/api/account?email=erin@coursepark.com&password=xxx"

##Trigger API call (Post)

    curl --user 2b1248363104f017ae8a540814cbf3f8:e9b8feff6cb5b64d455dbe36d6e5acb 1 -d "email=erin@api1.com&firstname=erinApi1&lastname=WuApi1&password=Chia-Ling&activate=0&publicProfile=0" http://secure.coursepark.local/api/learning-network/1232/user

    curl --user 'erin@coursepark.com:letmein!' -d "email=erin93@pps.net&firstname=erin3&lastname=erin3" -d "campusUID=9193" secure.coursepark.local/api/user-single-sign-on

OR

    curl --user 2b1248363104f017ae8a540814cbf3f8:e9b8feff6cb5b64d455dbe36d6e5acb1 http://secure.coursepark.local/api/learning-network/1232/course

##Create API key

    https://serebra.jira.com/browse/CP-945

## Run API
    PostMan - https://chrome.google.com/webstore/detail/fdmmgilgnpjigdojojpjoooidkmcomcm
    - provide the username/password for a superadmin under "Basic Auth" tab
    - select "POST" option
    - provide the required params
    - url http://secure.coursepark.local/api/user-single-sign-on