## Use cases
For those who may be interested, there are three express application simulating one identity provider and service provider.

Please install all dependencies before start those three servers:
```bash
$ cd example/
$ npm install
$ nodemon app
```

* localhost:3001 idp
* localhost:4002 sp1
* localhost:4003 sp2

### Implementation 1 - Basic login
Access the above three homepage, you are able to login all three portals without using any single-sign-on strategies, the login credentials are as follow:
```
username: admin@idp.com (idp)/ admin@sp1.com (sp1)/ admin@sp2.com (sp2)
password: admin123
```
### Implementation 2 - IdP-initiated Single Sign On (SSO)
1. Login `http://localhost:3001` first which is our `idp`.
2. Under the list of services, select one of those services and click login. (e.g. localhost:4002)
3. A SAML response message w/o signature will send back to the assertion consumer service in `sp1`.
4. `sp1` will validate and parse the response message to confirm the user is authenticated.
5. Login to sp1 and redirect to the main page of sp1.
6. Login user with email `admin@sp1.com` is shown on screen.
7. Steps (1-6) can be repeated to login `sp2`

#### Backend code:
In our basic solution, email is assumed to be an unique field and used to identify each user. There is a one-to-many user email mapping in identity provider. When SAML response message is sent, the associated email is included in <saml:NameID> field. In our example, we hard coded the association but better use database to do it in practical.
```javascript
/*
  example/idp/routes/sso.js
*/
  var epn = {
      'admin@idp.com' : {
          assoHash: '$2a$10$/0lqAmz.r6trTurxW3qMJuFHyicUWsV3GKF94KcgN42eVR8y5c25S',
          app: {
              '369550': {
                  assoSpEmail: 'admin@sp1.com'
              },
              '369551': {
                  assoSpEmail: 'admin@sp2.com'
              }
          }
      }
  };
```
### Implementation 3 - SP-initiated Single Sign On (SSO) (Redirect binding)
1. Access `http://localhost/4002/login` which is the login page of `sp1`.
2. Click the login link next to "SP-initiated Single Sign On (Redirect binding)".
3. `sp1` issues a request w/o signature embeded in URL (GET), to `idp` endpoint of single sign on service.
4. If you don't have security context in our `idp`, it will redirect to the login portal of `idp`.
5. If user credentials are correct, `idp` validates request sends a SAML response with associated email to `sp1`.
6. `sp1` will validate and parse the response message to confirm the user is authenticated.
7. Login user with email `admin@sp1.com` is shown on screen.
8. Steps (1-7) can be repeated to login `sp2`

#### Backend code:
We implement Redirect binding using URL redirect. The redirect URL has the format  `http://localhost:3001/sso/SingleSignOnService?SAMLRequest=@SAMLRequest&SigAlg=@SigAlg&RelayState=@RelayState&Signature=@Signature`. Notice that `RelayState`, `SigAlg` and `Signature` are optional depending on the perference of `idp`. `SigAlg` and `Signature` will be issued only when `WantAuthnRequestsSigned` is set to true in idp metadata.
```javascript
/*
    sp1/routes/sso.js
    /sso/spinitsso-redirect is the link to initiate redirect-binding sso from sp
*/
router.get('/spinitsso-redirect',function(req,res){
    sp.sendLoginRequest(idp,'redirect',function(url){
        // url is a string, e.g. http://localhost:3001/sso/SingleSignOnService?SAMLRequest=...
        res.redirect(url);
    });
});
```
### Implementation 4 - SP-initiated Single Sign On (SSO) (POST binding)
1. Access `http://localhost/4002/login` which is the login page of `sp1`.
2. Click the login link next to "SP-initiated Single Sign On (Post binding)".
3. `sp1` issues a SAML request w/o signature in a form post to `idp` endpoint of single sign on service (POST).
4. If you don't have security context in our `idp`, it will redirect to the login portal of `idp`.
5. If user credentials are correct, `idp` validates request sends a SAML response with associated email to `sp1`.
6. `sp1` will validate and parse the response message to confirm the user is authenticated.
7. Login user with email `admin@sp1.com` is shown on screen.
8. Steps (1-7) can be repeated to login `sp2`

### Backend code:
We implement POST binding using an automatic form submit. Once the `idp` validates and parses the SAML request from `sp1` succcessfully, it will render the parse result to a new page defined in `views/actions.handlebars` as follow:
```javascript
/*
    idp/routes/sso.js
*/
router.post('/SingleSignOnService/:id',function(req,res){
    // ...
    assoIdp.parseLoginRequest(targetSP,'post',req,function(parseResult){
        // ...
        assoIdp.sendLoginResponse(targetSP,parseResult,'post',req.user,function(response){
            res.render('actions',response);
        });
    });
});
/*
  parseResult is an object with parameters as follow:

  + entityEndpoint:   endpoint of the form
  + actionType:       declares the type of actions (SAMLRequest/SAMLResponse/LogoutRequest/LogoutResponse)
  + actionValue:      base64 encoded value
  + relayState:       used for deeper link
*/
```
```html
<form id="saml-form" method="post" action="{{entityEndpoint}}">
    <input type="hidden" name="{{actionType}}" id="{{actionType}}" value="{{actionValue}}" />
    {{#if relayState}}
        <input type="hidden" name="RelayState" id="relayState" value="{{relayState}}" />
    {{/if}}
</form>
<script type="text/javascript">
    (function(){
        document.forms[0].submit();
    })();
</script>
```

### Implementation 5 - Basic Logout
Access the above three homepage after login, you are able to logout all three portals independently without using any single-sign-on strategies.

### Implementation 6 - IdP-initiated Single Logout (SLO)
1. Login `sp1` and `sp2`.
2. Login `idp` and access its management console. http://localhost:3001.
3. Under the list of services, click the login next to `Logout all services`.
4. `idp` issues a logout request w/o signature to the `sp1`.
5. `sp1` validates the logout request and logout the user.
6. `sp1` sends a logout response w/o signature to the `idp`.
7. There exists a field called `relayState` which is used to specified the redirect destination after user logout.
8. `idp` issues another logout request w/o signature to the `sp2`.
9. `sp2` validates the logout request and logout the user.
10. `sp2` sends a logout response w/o signature to the `idp`.
11. Since no more participating service providers, therefore user is also logged out from `idp`.
12. Redirect to the `idp` login portal http://localhost:3001/login.
13. When accessing `sp1` and `sp2`, the browser will redirect you to the corresponding login page.

#### Backend code:
We have set `relayState` to go through all participating service providers. When user is logged out from `idp`, also indicated that logged out from `sp1` and `sp2` in our example.