Below are screenshots documenting OAuth2 Authorization server setup used by the project. These screenshots are informative only, you need to perform your own setup according to your specific site needs.
 
## SSL/TLS
![SSL TLS Configuration](images/Capture1.PNG)

## OAuth2 Server
General settings
![General](images/Capture2_1.PNG)
JWT settings 
![JWT server](images/Capture2_2.PNG)
further, I use %OAuth2.Server.JWT for _Generate Token Class_ in _Customization settings_ and define _special-deals_ scope

## OAuth2 Client
Create ang_app client, confidential, supporting at least Implicit grant type, reditect URI(s): http://localhost:4200/deals/ (and alternate ones if needed)
authentication type: client secret JWT, Authentication Signing Algorithm: HS256,
launch URL: http://localhost:4200/home
JWT settings
![JWT client](images/Capture3_1.PNG)
