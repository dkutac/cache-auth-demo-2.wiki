## Files of interest
Among of many files, that add up to the project, those are of most interest as they are directly related to the Oauth2 flow.
### app-setting.ts
This file defines common values that you need to provide in your specific environment, e.s. authorization server's address
### auth-isc-config.ts
This file provides OAuth2 details needed by the client to talk to authorization server, it contains urls fo auth servers endpoints as well as client id, scope and some jwks keys for static configuration and some hints.
### auth-isc-config-dynamic-discovery.ts
This file provides OAuth2 details needed by the client to use dynamic discovery, endpoints, client id etc...
### auth-service.ts
This file implements authorization service
### deal-service.ts
This file implements deals service to handle both public and special deals where special deals are using Oauth2 access token to pass along with REST call to the resource (data) server.
### app.component.ts
This component initiates the OAuth2 implicit flow as defined in the angular-oauth2-oidc library.  
