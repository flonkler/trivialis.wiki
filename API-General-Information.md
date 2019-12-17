Trivialis features a robust backend API. The API can be accessed with `HTTPS` requests and is used by the web frontend to manipulate content.

## General information

The API will only accept encrypted `HTTPS` requests. If the API receives an `HTTP` request, it will send an empty response with HTTP error code `403` (Forbidden).

### Authorization

Since almost all actions that involve manipulating content require proper authorization, Trivialis uses JSON web tokens (JWT) to authorize API requests. A JWT needs to be put into the `Authorization` header, as follows:

```
Authorization: Bearer <token>
```

If the authorization fails, the JSON response will contain an `unauth` attribute, which encodes the authorization error (e. g. Malformed token, Token expired, etc.). You can find out more in the section asdf.