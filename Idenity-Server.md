# Idenity Server structure

# Description

This service is in charge of CRUD operations of user on the sql database and serving them via RESTful Api

---

## Routes

#### GET /users

    serves all users from the database

#### GET /users/{uuid}

    serves a specific user and user's address from database from the database

#### POST /users

    create new user to the database and serve him back including his generated uuid

#### PUT /users/{uuid}

    update a specific user in database and serve him back

#### DELETE /users/{uuid}

    delete a specific user in the database and serve him back

# Services interfaces

# Repositories interfaces

## IUserRepository

responsible for querying the database for users table.

- addUser(user: IFakeLookUser): Promise<IUser>
- getByUserUUID(uuid: string): Promise<IUser>
- getUsersById(ids: string[]): Promise<IUser[]>
- removeUserById(userId: string): Promise<boolean>
- UpdateUser(user: IFakeLookUser): Promise<boolean>

## Models

- ### User

  - id: uuid
  - name: string
  - birthDate : date
  - AddressId: uuid FK
  - AuthId: string FK

- ### Address
  - id: uuid
  - city: string
  - country : string
  - street: string
  - houseNo: string
  - aptNo: string
