Auth0 requires creating an account, first. ToF works fine using their free-to-use services. Their paid services allow for integrating with enterprise level authentication providers, such as "Microsoft Accounts" and "Microsoft Azure AD". This, however, is not required for ToF.

# Auth0 Configuration

Create an application for ToF with the following:

* Application Type: Single Page Application
* Advanced Setings
  * OAuth
    * JsonWebToken Signature Algorithm: RS256

# ToF Configuration

* auth.clientId = keycloak clientId
* auth.domain = \<public url that tof is hosted at>
* auth.scope = openid profile name email
* auth.secret = keycloak app > credentials tab > "Secret"
* auth.issuer = <auth0 domain url>
  * Ex: https://trifolia.auth0.com/
* auth.userInfoUrl = <auth0 domain url>/.well-known/jwks.json
  * Ex: https://trifolia.auth0.com/.well-known/jwks.json