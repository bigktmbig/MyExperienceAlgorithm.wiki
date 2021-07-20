

=================================assign variable token
var jsonData = JSON.parse(responseBody);
postman.setEnvironmentVariable("access_token_user", jsonData.token);