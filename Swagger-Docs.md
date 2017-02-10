Once you have installed appy and seeded the database with ``$ gulp seed``, you are ready to start exploring your endpoints via the swagger docs.  Using the default configuration, you can start up your server with ``$ gulp`` and point a browser to [http://localhost:8125/](http://localhost:8125/) to view the swagger docs.  

To login, expand the ``POST /user/login`` endpoint, click on the box under ``Example Value`` to the right to populate the request body on the left, and use values ``test@superadmin.com`` for the email and ``root`` for the password.  Now click the ``Try it out!`` button under the body.  This should give you a response similar to the following:

```javascript
{
  "user": {
    "_id": "589d819ac621aa3b512e03f2",
    "email": "test@superadmin.com",
    "password": "",
    "role": "589d8199c621aa3b512e03e3",
    "createdAt": "2017-02-10T09:02:18.915Z",
    "updatedAt": "2017-02-10T09:02:18.915Z",
    "isDeleted": false,
    "permissions": [],
    "groups": [],
    "isActive": true,
    "__v": 0
  },
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzZXNzaW9uSWQiOiI1ODlkODY5NzQzYmNkYjNiZDZmN2RlNWUiLCJzZXNzaW9uS2V5IjoiYjNlZDM2MDQtZTFhYi00ZGY1LWE4MWEtNjk3NThiODc3OTAwIiwicGFzc3dvcmRIYXNoIjoiJDJhJDEwJDNoZ3ZUUDZYemEwT2s1bXQ2SkdnLnUwb1BaZzBsNjJWZUZXa21qcWFXL2hUd0xablZsQU1HIiwic2NvcGUiOlsiU3VwZXJBZG1pbiIsInJvb3QiXSwiaWF0IjoxNDg2NzE4NjE1LCJleHAiOjE0ODY3MzMwMTV9.eWb-_HiW28__HrR4IT9JFw9MQMkjgMxomxnA91xoG3A",
  "authHeader": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7ImVtYWlsIjoidGVzdEBzdXBlcmFkbWluLmNvbSIsInJvbGUiOiI1ODlkODE5OWM2MjFhYTNiNTEyZTAzZTMiLCJjcmVhdGVkQXQiOiIyMDE3LTAyLTEwVDA5OjAyOjE4LjkxNVoiLCJ1cGRhdGVkQXQiOiIyMDE3LTAyLTEwVDA5OjAyOjE4LjkxNVoifSwic2NvcGUiOlsiU3VwZXJBZG1pbiIsInJvb3QiXSwiaWF0IjoxNDg2NzE4NjE1LCJleHAiOjE0ODY3MTkyMTV9.gHSsRJAQIJKTMBgKw61M04ASAMBrfiqOOTR47CBZeWY",
  "scope": [
    "SuperAdmin",
    "root"
  ]
}
```

You can now copy the token values for either ``authHeader`` or ``refreshToken`` to access any endpoints requiring authentication (for more details on authentication check out the [authentication](https://github.com/JKHeadley/appy/wiki/Authentication) page).  To test this out, try pasting the token into the value for ``authorization`` on the ``GET /user`` endpoint, scroll down past the query parameters, and again click the ``Try it out!`` button.  This should respond with a list of the seed users.

Congrats! You can now use your token values (as long as they are valid) to explore the remaining endpoints and play with different query parameters.