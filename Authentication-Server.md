# Authentication Server structure
The service allows the user to authenticate in 3 ways - by register with email and password, with google oauth or facebook login. 
At sign in the service generates JWT for use with the other services.
The 3 services are not interchangble!
Note that if you use a google account registration, you can not register with the same email.

# Services interfaces
## IFakeLookAuthService - responsible for signin/signup with the user's email and password.
## IFacebookAuthService - responsible for sginin with facebook account.
## IGoogleAuthService - responsible for sginin with google account.