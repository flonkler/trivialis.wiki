The API will respond in the JSON format. The content type of the HTTP response is set to `application/json` and the character encoding is set to `UTF-8`.

## `unauth`

This attribute is only present, if an authorization error has occured. The numeric value encodes what went wrong when verifying the JWT.

**Type:** Number

**Semantic:**

| Value | Error | Description |
| ----- | ----- | ---------- |
| `1` | No JWT provided | The request doesn't contain a `Authorization` header. |
| `2` | Invalid JWT | The provided `Authorization` header is malformed (e. g. it didn't match `Bearer <token>`) or the JWT has an invalid signature. |
| `3` |  Expired JWT | The JWT is valid but the tokens expiration time has been exceeded. |

## `err`

This attribute is only present, if an error has occured during an arbitrary action (e. g. creating a new field). Hence, it can be used to detect whether a request was successful or not. The `err` attribute contains a description of the error, that can be displayed to the user.

**Type:** String

**Example:**

``` js
$.post('/backend/login.php', {
  username: 'wrong user',
  password: '123'
}).done(function(data) {
  if (data.err) console.log(data.err);
});
// "Login failed! Unable to authenticate user"
```