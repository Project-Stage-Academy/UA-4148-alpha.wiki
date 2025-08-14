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