The API will respond a JSON message. The content type of the HTTP response is set to `application/json` and the character encoding is set to `UTF-8`.

## `unauth`

The attribute is only present, if an authorization error has occured. The numeric value encodes what went wrong when verifying the JWT.

**Type:** Number

**Semantic:**

| Value | Error | Description |
| ----- | ----- | ---------- |
| `1` | No JWT provided | The request didn't contain a `Authorization` header. |
| `2` | Invalid JWT | The provided `Authorization` header was malformed (e. g. it didn't match `Bearer <token>`) |
| `3` |  Expired JWT | a |