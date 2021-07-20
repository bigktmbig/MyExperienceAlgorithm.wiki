

=================================assign variable token
var jsonData = JSON.parse(responseBody);
postman.setEnvironmentVariable("access_token_employee", jsonData.data.access_token);