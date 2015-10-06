##ServiceProvider

An entity which provides services/resources.

###Constructor

####saml.ServiceProvider (setting, metadata)
Construct it by both metadata and setting.

####saml.ServiceProvider (metadata)
Construct it by importing metadata, use unless you confirm that the idp follows our default setting.

####saml.ServiceProvider (setting)
(Advanced) Construct it by custom setting, a new metadata will be also generated.

`metadata <string>` Path of the metadata (e.g. ./path/mymetadata.xml)<br/>
`setting <object>` Declares the preference of service provider

* `requestSignatureAlgorithm <string|optional>` Default is RSASHA1
* `loginRequestTemplate <string|optional>` Login request template (#1)
* `logoutResponseTemplate <string|optional>` Logout response template (#1)
* `generateID <function|optional>` Function to generate the ID of request/response
* `privateKeyFile <string|optional>` File path of .pem file
* `privateKeyFilePass <string|optional>` Set if your .pem file has protected passphrase (recommend)
* `nameIDFormat <[string]|optional>` Define the support name ID format
* `singleLogoutService <[object]|optional>` Define binding location of each logout service (#3)
* `wantAssertionsSigned <boolean|optional>` Define if signed assertion is needed (Default is false) (#4)
* `wantLogoutRequestSigned <boolean|optional>` Define if signed logout request is needed (Default is false) (#5)
* `entityID <string>` Define the entity ID, a.k.a issuer
* `assertionConsumerService <[object]>` Define binding and location of each single assertion consumer service
* `signingCertFile <string>` File path of .cer file which is your X.509 certificate (#2)

#####Remarks:

1. Need to set up another callback function in order to dynamically replace the tag in template
1. We recommend to have signature so this field should be specified when metadata is not imported
1. Optional depends on whether you provide logout service in your user case
1. Identity Provider signs login assertion (response) if set to true
1. Identity Provider signs logout request if set to true

###Example
```javascript
// Sample of IDP setting used to construct an service provider
var spSetting = {
    entityID:'https://sp.example.org/metadata',
    nameIDFormat:['urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress'],
    privateKeyFile: './privateKey.pem',
    privateKeyFilePass: 'myPassword',
    signingCertFile: './certificate.cer',
    assertionConsumerService:[{
        Binding: 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST',
        Location: 'https://sp.example.org/sso/acs'
    },{
        Binding: 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect',
        Location: 'https://sp.example.org/sso/acs'
    }],
    singleLogoutService:[{
        Binding: 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST',
        Location: 'https://sp.example.org/sso/slo'
    },{
        Binding: 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect',
        Location: 'https://sp.example.org/sso/slo'
    }]
};

// Example 1: Construct Service Provider manually
var sp = saml.ServiceProvider(spSetting);

// Example 2: Construct Service Provider with metadata and without signing key
var sp = saml.ServiceProvider('./metadata_sp.xml');

//  Example 3: Construct Service Provider with metadata and include signing key
var sp = saml.ServiceProvider({
    privateKeyFile: './privateKey.pem',
    privateKeyFilePass: 'myPassword'
},'./metadata_sp.xml');
```