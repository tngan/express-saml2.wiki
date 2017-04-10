## Customization
### Custom template for login/logout
Developer can design their own request and response template for login and logout respectively. There are optional parameters in entity setting. For example, add `loginResponseTemplate`, `logoutRequestTemplate` in the setting object when `idp` is constructed, and `loginRequestTemplate`, `logoutResponseTemplate` in the setting object when `
```javascript
// Load the template every time before each request/response is sent
var idp = saml.IdentityProvider({
    //...
    loginResponseTemplate: './loginResponseTemplate.xml',
    logoutRequestTemplate: './logoutRequestTemplate.xml'
    //...
},'./metadata_idp.xml');
// or load the template once the application is cached
var idp = saml.IdentityProvider({
    //...
    loginResponseTemplate: '<saml:...>',
    logoutRequestTemplate: '<saml:...>'
    //...
},'./metadata_idp.xml');
```
There is a callback function `rcallback` in each sending action. It will only be called before sending the request/response when custom template is specified. Otherwise, it uses the default template specfied in `SamlLib.js`. The following section is an example using the custom template.
```javascript
// Access http://localhost:4002/sso/spinitsso-redirect to initiate single sign on service
router.get('/spinitsso-redirect',function(req,res){
    sp.sendLoginRequest(idp,'redirect',function(url){
        res.redirect(url);
    },function(loginRequestTemplate){
        // Here is the callback function for custom template
        // the input parameter is the value of loginRequestTemplate
        // The following is the input parameter of rcallback in different actions
        // sp.sendLoginRequest -> loginRequestTemplate
        // sp.sendLogoutResponse -> logoutResponseTemplate
        // idp.sendLoginResponse -> loginResponseTemplate
        // idp.sendLogoutRequest -> logoutRequestTemplate
        return replaceTagFromTemplate(loginRequestTemplate);
        // replaceTagFromTemplate is a function to do dynamically substitution of tags
    });
});
```
Developers may want to use our default tag replacement `SamlLib.replaceTagsByValue(rawXML,tagValues)` instead of writing their own `replaceTagFromTemplate`. It replaces all defined tags in the input xml string.
```javascript
var requestTags = require('./urn').tags.request;
/**
  * @desc Repalce the tag (e.g. {tag}) inside the raw XML
  * @param  {string} rawXML      raw XML string used to do keyword replacement
  * @param  {array} tagValues    tag values
  * @return {string}
  */
replaceTagsByValue: function replaceTagsByValue(rawXML,tagValues){
    Object.keys(requestTags).forEach(function(t){
        rawXML = rawXML.replace(new RegExp(requestTags[t],'g'),tagValues[t]);
    });
    return rawXML;
}
```
### Release metadata in public
Developer can decide to release the entity metadata publicly.
```javascript
router.get('/metadata',function(req, res, next){
    res.header('Content-Type','text/xml').send(idp.getMetadata());
});
```
### Additional validation
There is a callback function in each sending action. It only checks the signature (if any), the issuer name and timestamp, but developers may want to validate the request/response more than that. Here is the example:
```javascript
/*
* sp1/routes/sso.js
* http://localhost:4002/sso/acs is the endpoint of assertion consumer service in sp1
*/
router.post('/acs',function(req,res,next){
    sp.parseLoginResponse(idp,'post',req,function(parseResult){
        // Your code will be here
        // parseResult is an object consists of
        // + samlContent <string>   plain-text version of request
        // + extract <object>       object including values of NameID, Audience, Attributes
    });
});
```