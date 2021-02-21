# Description
The service allows the user to authenticate in 3 ways - by register with email and password, with google oauth or facebook login. 
At sign in the service authenticates the user and generates JWT.
The 3 services are not interchangble!
Note that if you use a google account registration, you can not register with the same email.

***

# Routes
### /auth/facebook
- #### /signin
       sign in/ sign up with facebook account
### /auth/google
- #### /signin
      sign in/ sign up with google account
### /auth/fakelook
- #### /signin
      sign with email and password
- #### /signup
      sign up to fakelook with email and password
- #### /reset
      reset user password
### /auth
- #### /validate
      validates the JWT access token.
- #### /refresh
      refreshes the JWT access token.
- #### /logout
      remvoes the JWT refresh token.

***

# Services interfaces
## IFakeLookAuthService 
 > responsible for signin, signup and password change with the user's email and password.

- resetPassword(email: string, oldPassword: string, newPassword: string, cofrimNewPassowrd: string): Promise<boolean>
- signIn(email: string, password: string) => Promise<string>
 - signUp(email: string, password: string, confirmPassword: string) => Promise<string>

## IFacebookAuthService 
> responsible for sign in with facebook account.

- signIn(token: string, facebookId: string) => Promise<string>

## IGoogleAuthService 
> responsible for sginin with google account.

 - signIn(token: string) => Promise<string>

## IJWTService
 > responsible for signing JWT for the user's use.

 - signToken(payload: string | Buffer | object) : string,
 - validateToken(token: string): object | string

## IBlackListService
> responsible for blacklisting a refresh token
- blackListToken(token): Promise<boolean>
- isBlackedListed(token: string): Promise<boolean>

## IEmailValidator
> validates an email
- validate(email: string): Promise<boolean>
***

# Repositories interfaces
## IUserRepository
> responsible for querying the database for users table.

- addUser(user: IFakeLookUser): Promise<IUser>
- getByUserIdentifier(identifier: string): Promise<IUser>
- getUsersById(ids: string[]): Promise<IUser[]>
- removeUserById(userId: string): Promise<boolean>
- UpdateUser(user: IFakeLookUser): Promise<boolean>

## IBlackListRepository
> responsible for CRUD operations in the blacklsit table.
- blackListToken(token): Promise<boolean>
- isBlackListed(token): Promise<boolean>

***

# Models
## User
- id: string
- identifier: string
- password: string
- isOAuthUser: boolean

## RefreshToken
- id: number
- token: string
