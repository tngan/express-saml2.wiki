## Identity Provider

An entity which authenticates the users.

### Constructor

#### saml.IdentityProvider (setting, metadata)
Construct it by using both metadata and setting

#### saml.IdentityProvider (metadata)
Construct it by importing metadata, use unless you confirm that the idp follows our default setting

#### saml.IdentityProvider (setting)
(Advanced) Construct it by custom setting, a new metadata will be also generated

`metadata <string>` - path of the metadata (e.g. ./path/mymetadata.xml)<br/>
`setting <object>` - declares the preference of identity provider

+ `requestSignatureAlgorithm <string|optional>` Signature algorithm and default is RSASHA1.
+ `loginResponseTemplate <string|optional>` Login response template (#1)
+ `logoutRequestTemplate <string|optional>` Logout request template (#1)
+ `generateID <function|optional>`  Identifier generation of request/response
+ `privateKeyFile <string|optional>` File path of .pem file for signature
+ `privateKeyFilePass <string|optional>` Set if your .pem file has protected passphrase (recommend)
+ `nameIDFormat <[string]|optional>` Define the support name ID format
+ `singleLogoutService <[object]|optional>` Define binding and location of each single logout service (#3)
+ `wantAuthnRequestsSigned <boolean|optional>` Define whether login request need signature (Default is false) (#4)
+ `wantLogoutResponseSigned <boolean|optional>` Define whether logout response needs signature (Default is false) (#5)
+ `isAssertionEncrypted <boolean|optional>` Define whether assertion in response is encrypted
+ `encPrivateKeyFile <string|optional>`File path of .pem file for assertion encryption
+ `encPrivateKeyFilePass <string|optional>` Set if your .pem for assertion encryption has protected passphrase (recommend)
+ `dataEncryptionAlgorithm <string|optional>` XML Encryption algorithm for data, default is AES256
+ `keyEncryptionAlgorithm <string|optional>` XML Encryption algorithm for key, default is RSA_1_5
+ `entityID <string>` Define the entity ID, a.k.a issuer
+ `singleSignOnService <[object]>` Define binding and location of each single sign on service
+ `signingCertFile <string>` File path of .cer file which is your X.509 certificate (#2)

#### Remarks:

1. Need to set up another callback function in order to dynamically replace the tag in template
1. We recommend to have signature so this field should be specified when metadata is not imported
1. Optional depends on whether you provide logout service in your user case
1. Service Provider signs login request if set to true
1. Service Provider signs logout response if set to true

### Example
```javascript
// Sample of IDP setting used to construct an identity provider
var idpSetting = {
    entityID:'https://idp.example.org/metadata',
    nameIDFormat:['urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress'],
    privateKeyFile: './privateKey.pem',
    privateKeyFilePass: 'myPassword',
    signingCertFile: './certificate.cer',
    singleSignOnService:[{
        Binding: 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST',
        Location: 'https://idp.example.org/sso/SingleSignOnService'
    },{
        Binding: 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect',
        Location: 'https://idp.example.org/sso/SingleSignOnService'
    }],
    singleLogoutService:[{
        Binding: 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST',
        Location: 'https://idp.example.org/sso/SingleLogoutService'
    },{
        Binding: 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect',
        Location: 'https://idp.example.org/sso/SingleSignOnService'
    }]
};

// Example 1: Construct Identity Provider manually
var idp = saml.IdentityProvider(idpSetting);

// Example 2: Construct Identity Provider with metadata and without signing key
var idp = saml.IdentityProvider('./metadata_idp.xml');

//  Example 3: Construct Identity Provider with metadata and include signing key
var idp = saml.IdentityProvider({
    privateKeyFile: './privateKey.pem',
    privateKeyFilePass: 'myPassword'
},'./metadata_idp.xml');
```

### Methods
#### idp.sendLoginResponse (sp, requestInfo, binding, user, callback, rcallback)
Generates the login response and callback to developers to design their own method

* `sp <ServiceProvider>` Declare the target entity
* `requestInfo <object>` Callback parameter from parseLoginRequest (set null when idp-initiated)
* `binding <string` Define the binding used to send login response, only support 'post'
* `user <object>` User information in your session (e.g. req.user)
* `callback <function>` Function with parameters rendered in a form post
* `rcallback <function|optional>` Function with loginResponseTemplate defined in setting object (#1)

#### idp.parseLoginRequest (sp, binding, req, callback)
Validation and callback with parsed URL parameters (#2)

* `sp <ServiceProvider>` Declare the source entity
* `binding <string>` Define the binding of login request is received, 'post' or 'redirect'
* `req <object>` req object in express
* `callback <function>` Function with parameter

#### idp.sendLogoutRequest (sp, binding, user, relayState, callback, rcallback)
Generates the logout request and callback to developers to replace user-defined tags in xml

* `sp <ServiceProvider>` Declare the target entity
* `binding <string>` Define the binding used to send logout request, 'post' or 'redirect'
* `user <object>` User information in your session (e.g. req.user)
* `relayState <string>` URL to which to redirect the user when logout is complete
* `req <object>` req object in express
* `callback <function>` Function with parameter
   - `callback(url)` url is the logout request redirect URL (Redirect binding)
   - `callback(obj)` parameters rendered in a form post (Post binding)
* `rcallback` <function|optional>` Function with logoutRequestTemplate defined in setting object (#1)

#### idp.parseLogoutResponse(sp,binding,req,callback)
Validation and callback with parsed URL parameters

* `sp <ServiceProvider>` Declare the source entity
* `binding <string>` Define the binding of logout response is received, 'post' or 'redirect'
* `req <object>` req object in express
* `callback <function>` Function with parameters

#### Remarks:
1. User can replace the tags in their custom logout request template in `rCallback`.
1. We provide basic checking, user can continue their checking in `callback`.