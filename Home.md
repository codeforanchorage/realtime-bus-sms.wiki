Welcome to the realtime-bus-sms wiki!

Info on changing SmsUrl though the API: curl -Post --data "SmsUrl=http://[phone url]" https://api.twilio.com/2010-04-01/Accounts/[SID]/IncomingPhoneNumbers/[PhoneSID] -u 'usedid:auth'

https://www.twilio.com/docs/api/rest/incoming-phone-numbers
