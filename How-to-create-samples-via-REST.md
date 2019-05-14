# Get an authentication token
To be able to call any REST service you need to have an authentication token. This token will allow you to call any service as if you were interacting with the application via web browser.

[[images/browser_authenticate.png]]

***

When an user is authenticated in the login screen, a request is send to the authentication endpoint
`http://<APP_CONTEXT>/api/authenticate`
[[images/rest_authenticate_rq.png]]
This **POST** request includes a body with the credentials in a JSON object for the user to authenticate
```javascript
    {"username":"<LOGIN>","password":"<PASSWORD>"}
```

***


[[images/rest_authenticate_rs.png]]

[[images/rest_call_api_authenticated.png]]

# Call service