This authentication option uses Microsoft Online Security Token Service `https://login.microsoftonline.com/extSTS.srf` and SAML tokens in order to obtain authentication cookie. As soon as cookie obtained, you need to attach it to your http request in order to run authenticated queries against SharePoint Online.   

### Credential options:
 - `username` - required string, username for SharePoint Online, for example [your user]@[your company].onmicrosoft.com
 - `password` - required string, password  

### Resolving object:
```javascript
{
  headers: {
    'Cookie': '<FedAuth authentication cookie>'
  }
}
```

### Configuration required:
No additional configuration required, since you simply supplying user credentials. 
