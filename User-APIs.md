## User Api 

Here's a list of API related to user services. 

A client can requests an user access token using the passport routes, see more in the **passport page**. 

------



> **Name** : user.signup
>
> **Method** : POST 
>
> **URl** : localhost:8000/api/auth/signup
>
> **params** : name, email, password
>
> **response example**: 

```json
{
    "message": "Registration failed",
    "errors": {
        "name": [
            "The name field is required."
        ],
        "email": [
            "The email field is required."
        ],
        "password": [
            "The password field is required."
        ]
    }
}
```

------



> **Name** : user.forgot
>
> **Method** : POST 
>
> **URl** : localhost:8000/api/auth/forgot
>
> **params** : email
>
> **special requirements:** smtp enabled
>
> **response example**: 

```json
{
    "message": "We have e-mailed your password reset link!"
}
```

------



> **Name** : user.reset
>
> **Method** : POST 
>
> **URl** : localhost:8000/api/auth/reset
>
> **params** : token, email, password, password_confirmation
>
> **response example**: 

```json
{
    "message": "Your password has been reset!"
}
```

------



> **Name** : user.details
>
> **Method** : GET
>
> **URl** : localhost:8000/api/user
>
> **params** : none
>
> **special requirements:** Authentication 
>
> **response example**: 

```json
{
    "id": 1,
    "name": "Charlemagne",
    "role": 1,
    "email": "cyber@punk.com",
    "email_verified_at": null,
    "created_at": "2077-08-25 16:14:54",
    "updated_at": "2077-08-27 17:36:30"
}
```

------



> **Name** : user.files
>
> **Method** : GET
>
> **URl** : localhost:8000/api/users/{id}/files
>
> **params** : none
>
> **response example**: 

```json
{
    "content": [
        {
            "id": 1,
            "uid": "graph5d62f4e0b6a12",
            "name": "graph",
            "author": "anonymous",
            "extension": "png",
            "influence": 0,
            "user_id": 2,
            "folder_id": 1,
            "created_at": "2019-08-25 20:51:44",
            "updated_at": "2019-08-25 20:51:44"
        }
    ],
    "error": null
}
```

------







