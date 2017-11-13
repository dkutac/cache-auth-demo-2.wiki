Below are screenshots documenting OAuth2 Authorization server setup used by the project. These screenshots are informative only, you need to perform your own setup according to your specific site needs.
 
## SSL/TLS
![SSL TLS Configuration](images/Capture1.PNG)

## OAuth2 Server
General settings
![General](images/Capture2_1.PNG)
JWT settings 
![JWT server](images/Capture2_2.PNG)

Further, I use %OAuth2.Server.JWT for _Generate Token Class_ in _Customization settings_ and define _special-deals_ scope

## OAuth2 Client
Create ang_app client, confidential, supporting at least _Implicit_ grant type, redirect URI(s): http://localhost:4200/deals/ (and alternate ones if needed)

authentication type: _client secret JWT_, Authentication Signing Algorithm: _HS256_,
launch URL: _http://localhost:4200/home_

JWT settings
![JWT client](images/Capture3_1.PNG)
here is the full URL for retrieving JWKS as it is not clearly visible in the screenshot: _https://desktop-mcrlqhd/cache/oauth2/jwks_

**Please make sure you use proper server name/address in all URLs!**