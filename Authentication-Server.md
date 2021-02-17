# Authentication Server structure
The service allows the user to authenticate in 3 ways - by register with email and password, with google oauth or facebook login. 
At sign in the service generates JWT for use with the other services.
The 3 services are not interchangble!
Note that if you use a google account registration, you can not register with the same email.

# Routes
## /facebook
- ### /signin
sign in/ sign up with facebook account
## /google
- ### /signin
sign in/ sign up with google account
## /fakelook
- ### /signin
sign with email and password
- ### /signup
sign up to fakelook with email and password


# Services interfaces
## IFakeLookAuthService 
responsible for signin/signup with the user's email and password.

- signIn(email: string, password: string) => Promise<string>
- signUp(email: string, password: string, confirmPassword: string) => Promise<string>

## IFacebookAuthService 
responsible for sginin with facebook account.

- signIn(token: string, facebookId: string) => Promise<string>

## IGoogleAuthService 
responsible for sginin with google account.

- signIn(token: string) => Promise<string>

## IJWTService
responsible for signing JWT for the user's use.

- signToken(payload: string | Buffer | object) : string,
- verifyToken(token: string): object | string

# Repositories interfaces
## IFakeLookRepository
responsible for querying the database for fakeLookUser table.

- addUser(user: IFakeLookUser): Promise<IFakeLookUser>
- getByEmail(email: string): Promise<IFakeLookUser>
- getUsersById(ids: string[]): Promise<IFakeLookUser[]>
- removeUserById(userId: string): Promise<boolean>
- UpdateUser(user: IFakeLookUser): Promise<boolean>

## IFacebookRepository
responsible for querying the database for facebookUser table.

- addUser(user: IFacebookUser): Promise<IFacebookUser>
- getByUserId(userId: string): Promise<IFacebookUser>

# Models
## FakeLookUser
- id: string
- email: string
- password: string
- isEditable: boolean

## FacebookUser
- id: string
- facebookId: string