The backend consists of multiple PHP scripts that can be called individually. Each of these scripts has a specific function, for example user authorization or manipulating fields, etc.

Since each script handles requests and responses differently, how you can communicate with these different API entry points respectively.

## `/backend/login.php`

Can be used to receive a signed JWT when providing correct user credentials.

**Response:**

``` js
{
  // the base64 encoded JSON web token
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1Ni......"
}
```

**Example:**
``` js
$.post('/backend/login.php', {
  username: 'admin',
  password: 'admin-password'
}).done(function(data) {
  if (data.err) {
    // display error
    console.log(data.err);
  } else {
    // save token
    console.log(data.token);
  }
});

```
