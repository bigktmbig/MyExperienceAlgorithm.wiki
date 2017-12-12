* install model post: 
`{`
  `"appId": "com.love_bridge.v1",`
  `"appVersion": "1.2",`
  `"badge": 1,`
  `"created": "2017-12-08T08:00:53.122Z",`
  `"deviceToken": "f9owiq79gb0:APA91bHpFMOcNr9PKUN4WjQMXJlI7K0ymJJ_wk8FeqzlV1vSfmEOzGJTJhUcKoQSXyk1TZbT7rWQGV8u6hgTH44HVtLnErwHGbBbQjAYE-2VWrS1PVFOf_FQjC33kLjRcdQerHUs_CZk",`
  `"deviceType": "android",`
  `"modified": "2017-12-08T08:00:53.122Z",`
  `"status": "Active",`
  `"subscriptions": [`
    `"string"`
  `],`
  `"timeZone": "string",`
  `"userId": "1"`
`}`

* curl get registrationId(serverToken ad id thiết bị android): 
`curl -X POST --header "Authorization: key=AAAAjetdCGw:APA91bFE0zVu-6Jp5H8K-Ylvn6rFLNg2uiWnhHRLcOICYigOoAc_BbICSSAUim_IXEmDTEfV8Ckc2YGIaLehgf0qu9GT8iUap4VuitCyYml3NPk5A9e4ulvkY36Ghd02nbhTonbIk4-r" --Header "Content-Type: application/json" https://fcm.googleapis.com/fcm/send -d "{\"to\":\"APA91bHnNXDiAMNrhDyE9xYTAMdBsuqza0sZlyQdR5WM1GQCo_iHgFXOEGhDRlXTUMBOYgaKr6CoBAUDdWiPljmvoEj3I8eJCB5y_aZXYKsuBRJtpYWkXXIZUBj9DkrCVxvbBOa00LEp\",\"notification\":{\"body\":\"Firebase\"} \"priority\":\"high\"}"`

* curl push notification(serverApiKey ad registrationId thiết bị android của app):
`curl -X POST --header "Authorization: key=AIzaSyCZy2efY1j8A3QmTm79OjJFcVyUfcqN9GM" --Header "Content-Type: application/json" https://fcm.googleapis.com/fcm/send -d "{\"to\":\"f9owiq79gb0:APA91bHpFMOcNr9PKUN4WjQMXJlI7K0ymJJ_wk8FeqzlV1vSfmEOzGJTJhUcKoQSXyk1TZbT7rWQGV8u6hgTH44HVtLnErwHGbBbQjAYE-2VWrS1PVFOf_FQjC33kLjRcdQerHUs_CZk\",\"notification\":{\"body\":\"Firebase\"} \"priority\":\"high\"}"`
