Welcome to the UA-4148-alpha wiki!

### API Endpoints project convetion
Every route starts with `api/`


### Password reset API
_route:_ `users/reset-password-request` \
_expected request:_ `email`, `token` \
_response format:_
```
{
    "message": "If the email exist, a reset link has been send."
}
```

```
{
    "detail": "Invalid email or token."
}
```

_route:_ `users/reset-password` \
_expected request:_ `email`, `token`, `password`, `confirm_password` \
_response format:_
```
{
    "message": "If the email exist, a reset link has been send."
}
```

```
{
    "detail": "Passwords do not match." OR "Invalid email or token."
}
```

```
{
    "password": e.message
}
```

_route:_ `users/validate-reset-token` \
_expected request:_ `email`, `token` \
_response format:_
```
{
    "valid": True,
    "message": "Token is valid"
}
```

```
{
    "detail": "Invalid email or token."
}
```

###  API endpoints:
* > 
* Users:
  > Registration: http://localhost:8000/users/register/

  > Login: http://127.0.0.1:8000/api/users/login/

  > Get token: http://localhost:8000/api/token/

  > Refresh token: http://localhost:8000/api/token/refresh/

  > Logout: http://localhost:8000/api/logout/
* Startup
* Project

  > Get projects by Investor: http://127.0.0.1:8000/api/projects/

* Chat

  > [GET] Returns rooms where the authenticated user is a participant: http://127.0.0.1:8000/api/rooms/

  > [GET] Retrieve details of a specific room: http://127.0.0.1:8000/api/rooms/{room_id}/

  > [GET] Fetch latest messages in a room (default: 50). Messages are ordered ascending by timestamp: http://127.0.0.1:8000/api/rooms/{room_id}/messages/?limit=50

  > [POST] Marks all unread messages in the room as read (except those sent by current user): http://127.0.0.1:8000/api/rooms/{room_id}/read/

  > [POST] Sends a message to an existing room. If no room exists, one may be auto-created (depending on business rules: investors can start conversations): http://127.0.0.1:8000/api/messages/


