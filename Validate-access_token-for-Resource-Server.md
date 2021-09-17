By sending POST request with body param of access_token along Bearer Authorization header to /oauth2/validate, the result should be either

```json
{
  "status": 200,
  "token_valid": true
}
```

or
```
{
  "status": 400,
  "token_valid": false
}
```