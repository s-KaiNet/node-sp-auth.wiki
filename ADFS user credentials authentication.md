ADFS authentication uses adfs's usernamemixed endpoint (version 1.3) which is available in ADFS 2.0+ and **enabled by default**. In case if you have troubles authenticating with adfs, check if under adfs server this particular endpoint is enabled - AD FS -> Service -> Endpoints: 

![adfs enabled](img/adfs_enabled.png)  

### Credential options:
 - `username` - required string, your domain user name. Username can be provided in two forms: with domain and without domain. For example for user `johnsmith@contoso-corp.com` you need to provide `johnsmith@contoso-corp.com` as `username` option or `{username: 'johnsmith', domain: 'contoso', password: 'pass'}`. 
 - `password` - required string, password
 - `domain` - optional string, used when you are using short username form. The easiest way to know your current domain when you are inside corporation is to run `echo %USERDOMAIN%` in command line
 - `relyingParty` - required string, relying party name you provided when configuring ADFS. For on-premise you can get the name of the relying party by running `Get-SPTrustedIdentityTokenIssuer` cmdlet. You may have many trusted token issuers in your farm, you need to find the one responsible for ADFS authentication and copy `DefaultProviderRealm` param:

   ![relying party](img/relyingParty.png) 

   For SharePoint Online this parameter should be equal to `urn:federation:MicrosoftOnline`
 - `adfsUrl` - required string, url to your adfs server

### Example: 

```javascript
{
  username: 'johnsmith@contoso-corp.com',
  password: 'sd46$fFF$',
  relyingParty: 'urn:sharepoint:portal',
  adfsUrl: 'https://adfs3'
}
```
  OR
  
```javascript
{
  username: 'johnsmith',
  domain: 'contoso',
  password: 'sd46$fFF$',
  relyingParty: 'urn:sharepoint:portal',
  adfsUrl: 'https://adfs3'
}
```

### Resolving object:
```javascript
{
  headers: {
    'Cookie': '<FedAuth authentication cookie>'
  }
}
```

### Configuration required:
You need to have ADFS configured and working, usernamemixed endpoint (version 1.3) enabled on ADFS server.  
Also make sure that on your SharePoint web application root site collection is created.

### Sample using:

```javascript
var spauth = require('node-sp-auth');
var request = require('request-promise');

spauth
  .getAuth('https://sp2013dev/sites/dev', {
    username: 'johnsmith@contoso-corp.com',
    password: '[password]',
    relyingParty: 'urn:sharepoint:portal',
    adfsUrl: 'https://adfs3'
  })
  .then(function (data) {
    var headers = data.headers;
    headers['Accept'] = 'application/json;odata=verbose';

    request.get({
      url: 'https://sp2013dev/sites/dev/_api/web',
      headers: headers,
      json: true
    }).then(function (response) {
      console.log(response.d.Title);
    });
  });
```