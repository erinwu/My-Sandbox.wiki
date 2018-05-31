## DB

- update "user" set sms = ('{"number":""}')::JSON,preferences = ('{"notifications":{"sms":false,"email":true}}')::JSON where sms::text != '{"number":""}';- 
- select sms, * from "user" where sms::text != '{"number":""}'