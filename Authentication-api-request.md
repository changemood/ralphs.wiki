Followings are the note that might be usuful when we make request from front end
## create user
POST `/api/v1/users`  
params
```
{
    "user": {
        "email": "naohiro@test.com",
        "username": "naohiro",
        "password": "password"
        "password_confirmation": "password"
    }
}
```

## Sign in
POST `/api/v1/users/sign_in`  
params
```
{
    "user": {
        "login": "naohiro",
        "password": "password"
    }
}
```

## confirm email
GET `/api/v1/users/confirm`  
params
```
{
    "confirmation_token": "[FILTERED]"
}
```

## Request confirmation email again
POST `/api/v1/users/confirm`  
params
```
{
    "user": {
        "email"
    }
}
```

## reset password
PATCH `/api/v1/users/password`
params
```
{
    "user": {
        "reset_password_token": "[FILTERED]",
        "password": "[FILTERED]",
        "password_confirmation": "[FILTERED]"
    }
}
```

## Request reset password email
POST `/api/v1/users/password`
params
```
{
    "user": {
        "email"
    }
}
```

## Oauth  
## Google  
POST `/api/v1/users/google`  
params  
`{access_token: xxxxxxxxxxxxxxxx}`  
you will get access_token from google when user try to sign in with google on client side  
