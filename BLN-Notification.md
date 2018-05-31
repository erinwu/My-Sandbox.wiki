## Enable SMS

- update "user" set sms = ('{"number":""}')::JSON,preferences = ('{"notifications":{"sms":false,"email":true}}')::JSON where sms::text != '{"number":""}'; 
- select sms, * from "user" where sms::text != '{"number":""}'
- enable: https://bitbucket.org/coursepark/bln-cluster-kube/pull-requests/317
- disable: https://bitbucket.org/coursepark/bln-cluster-kube/pull-requests/318