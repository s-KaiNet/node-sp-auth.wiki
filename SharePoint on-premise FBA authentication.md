Form-based authentication for SharePoint on-premises. 

### Credentials options:
 - `username` - required string, fba username
 - `password` - required string, fba user password
 - `fba` - should be always equals to `true` for FBA authentiaction. Explicit indication, that FBA flow should be used

### Example: 

```javascript
{
    username: 'fba_user',
    password: 'P@ssword',
    fba: true
}
```

### Resolving object: 
```javascript
{
  headers: {
    'Cookie': 'FedAuth=77u/PD94bWwgdm....'
  }
}
```
### Configuration required:
Configured FBA web application. 

### Sample using:

```javascript
var spauth = require('node-sp-auth');
var request = require('request-promise');

spauth
  .getAuth('https://sp2013dev/sites/dev/', {
    username: 'fba_user',
    password: 'P@ssword',
    fba: true
  })
  .then(function (data) {
    var headers = data.headers;
    headers['Accept'] = 'application/json;odata=verbose';

    request.get({
      url: 'https://sp2013dev/sites/dev/_api/web',
      headers: headers,
      json: true,
      rejectUnauthorized: false
    }).then(function (response) {
      console.log(response.d.Title);
    });
  });

```