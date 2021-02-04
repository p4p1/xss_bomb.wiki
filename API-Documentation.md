## API Documentation

To work with this api you mostly will use the /api/:api_id endpoint. This endpoint is the one that will send you a notification when it receives a request.

### The different endpoints

| Route                   | Method  | Parameters                                               | Description                                           |
| :---------------------- | :-----: | :------------------------------------------------------: | :---------------------------------------------------- |
| /auth/login             | POST    | { 'username': '', 'password': '', 'notificationId': '' } | Login to the application                              |
| /auth/register          | POST    | { 'username': '', 'password': '' }                       | Create an account on the instance of the back-end.    |
| /user/check             | GET     |                                                          | Check if the current token is valid.                  |
| /user/get_api           | GET     |                                                          | Get your api Id to send requests to.                  |
| /user/get_notifications | GET     |                                                          | Get all of the notifications your account is tied to  |
| /user/change_username   | POST    | { 'username': '' }                                       | Change your username to the one provided in the form  |
| /user/change_password   | POST    | { 'password': '' }                                       | Change your password to the one provided in the form  |
| /api/:api_id            | GET     |                                                          | The request that has to be done by the target to get notified  |