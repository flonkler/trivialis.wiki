The backend consists of multiple PHP scripts that can be called individually. Each of these scripts has a specific function, for example user authorization or manipulating fields, etc.

Entry points:

- [/backend/login.php](#backendloginphp)
- [/backend/fields.php](#backendfieldsphp)
- [/backend/assets.php](#backendassetsphp)
- [/backend/pages.php](#backendpagesphp)

## `/backend/login.php`

### Request method: `POST`

Can be used to receive a signed JWT when providing correct user credentials. If the authorization fails, the response will contain the `err` attribute.

**Authorization required:** no

**Parameters:**

| Name | Description |
| ---- | ----------- |
| `username` | The username |
| `password` | The password |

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

## `/backend/fields.php`

### Request method: `GET`

Returns a list of fields.

**Authorization required:** yes

**Parameters:** _none_

**Response:**

``` js
{
  "fields": [
    {
      "id": "1",
      "name": "title",
      "content": "My Site"
    },
    ...
  ]
}
```

**Example:**

``` js
$.ajax({
  headers: { 'Authorization': 'Bearer ' + jwt },
  url: '/backend/fields.php',
  method: 'GET'
}).done(function(data) {
  console.log(data);
});
```

### Request method: `POST`

Create a new, modify or delete an existing fields. The mode of operation is determined by the `method` parameter.

**Authorization required:** yes

**Parameters:**

| Name | Description |
| ---- | ----------- |
| `method` | Can be either `"update"`, `"create"` or `"delete"`. |
| `id` | A number that identifies a field. Required for the update and delete method. Ignored otherwise. |
| `name` | The name of a field (must be unique). Required for the update and create method. Ignored otherwise |
| `content` | The content of a field. Required for the create and update method. Ignored otherwise. |

**Response:**

``` js
{}
```

**Example:**

Create a new field.
``` js
$.ajax({
  headers: { 'Authorization': 'Bearer ' + jwt },
  url: '/backend/fields.php',
  method: 'POST',
  data: {
    method: 'create',
    name: 'navbar__title',
    content: 'My awesome portfolio'
  }
}).done(function(data) {
  if (data.err) console.log(data.err);
  else console.log('created new field successfully');
});
```

***

Update an existing field.
``` js
$.ajax({
  headers: { 'Authorization': 'Bearer ' + jwt },
  url: '/backend/fields.php',
  method: 'POST',
  data: {
    method: 'update',
    // doesn't matter whether id is a Number or a String
    id: 2, 
    name: 'navbar__title',
    content: 'My super awesome portfolio'
  }
}).done(function(data) {
  if (data.err) console.log(data.err);
  else console.log('updated field successfully');
});
```

***

Delete a field.
``` js
$.ajax({
  headers: { 'Authorization': 'Bearer ' + jwt },
  url: '/backend/fields.php',
  method: 'POST',
  data: {
    method: 'delete',
    // doesn't matter whether id is a Number or a String
    id: 2
  }
}).done(function(data) {
  if (data.err) console.log(data.err);
  else console.log('deleted field successfully');
});
```

## `/backend/assets.php`

### Request method: `GET`

List all files and directories inside a specified directory. The directory must be the assets directory itself or must be contained by the assets directory in order to prevent file access in arbitrary locations.

**Authorization required:** yes

**Parameters:**

| Name | Description |
| ---- | ----------- |
| `path` | A relative or absolute path. If absent, empty (`""`) or `"/"` the current directory will be the assets directory |

**Response:**

``` js
{
  // the current working directory relative to the assets directory
  "cwd": "test",
  "contents": [
    { "name": "foo.txt", "type": "file" },
    { "name": "src", "type": "dir" },
    //...
  ]
}
```

### Request method: `POST`

Upload files to the server, rename or delete existing files. Renaming can also be used to move files (e. g. renaming `foo.txt` to `../bar.txt` will rename the file and move it to it's parent directory).

**Authorization required:** yes

**Parameters:**

| Name | Description |
| ---- | ----------- |
| `method` | Can be either `"upload"`, `"rename"` or `"delete"`. |
| `name` | The name of the file to be deleted or renamed. |
| `name_new` | Only required when renaming a file, `name` will be interpreted as the old filename. |

**Response:**

``` js
{}
```

**Example:**

Upload a file.

``` html
<input type="file" id="file-input" />
```

``` js
$('#file-input').on('change', function(e) {
  var data = new FormData();
  data.append('file', e.target.files[0]);
  data.append('method', 'upload');
  $.ajax({
    headers: { 'Authorization': 'Bearer ' + jwt },
    url: '/backend/assets.php',
    method: 'POST',
    data: data
  }).done(function(data) {
    if (data.err) console.log(data.err);
    else console.log('upload successful');
  });
});
```
The payload of the sent HTTP request might look something like this:
```
-----------------------------91519130618910745321043973880
Content-Disposition: form-data; name="file"; filename="foo.txt"
Content-Type: text/plain

Lorem ipsum
dolor sit amet.

-----------------------------91519130618910745321043973880
Content-Disposition: form-data; name="method"

upload
-----------------------------91519130618910745321043973880--
```

***

Delete a file.

``` js
$.ajax({
  headers: { 'Authorization': 'Bearer ' + jwt },
  url: '/backend/assets.php',
  method: 'POST',
  data: { method: 'delete', name: 'foo.txt' }
}).done(function(data) {
  if (data.err) console.log(data.err);
  else console.log('deleted file successfully');
});
```

***

Rename a file.

``` js
$.ajax({
  headers: { 'Authorization': 'Bearer ' + jwt },
  url: '/backend/assets.php',
  method: 'POST',
  data: { method: 'rename', name: 'foo.txt', name_new: 'bar.txt' }
}).done(function(data) {
  if (data.err) console.log(data.err);
  else console.log('renamed file successfully');
});
```

## `/backend/pages.php`

### Request method: `GET`

List all pages.

**Authorization required:** yes

**Parameters:** _none_

**Response:**

``` js
{
  "pages": [
    { "id": "21", "name": "navigation-bar", "route": null, "layout": null, "content": "..." },
    { "id": "22", "name": "homepage", "route": "/", "layout": "26", "content": "..."},
    //...
  ]
}
```

### Request method: `POST`

Modify or delete existing pages, create new pages.

**Authorization required:** yes

**Parameters:**

| Name | Description |
| ---- | ----------- |
| `method` | Can be either `"create"`, `"update"` or `"delete"`. |
| `id` | Unique integer that identifies the page. Obligatory parameter for the update and delete method. |
| `name` | Unique name of the page. Obligatory parameter for the create method. |
| `content` | HTML / TWIG code of the page. If this parameter is absent the content value will be set to `null` when updating a page. |
| `route` | Unique string that specifies the URL of the page. Can be `null`. If this parameter is absent, the route value will be set to `null` (this means that the page cannot be accessed directly) when updating or creating a page. |
| `layout` | Integer that references another page. The value can be `null` but musn't be the same as `id`. If this parameter is absent, the layout value will be set to `null` when updating or creating a page. |
