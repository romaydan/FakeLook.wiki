# Description

---

# Routes

## Friends

| Route            | Description                 | Type   | Body               | Params | Return   |
| ---------------- | --------------------------- | ------ | ------------------ | ------ | -------- |
| /:UserId         | return users friends ids    | GET    | -                  | userId | string[] |
| /                | remove friend               | DELETE | userId,friendId    | -      |          |
|                  |                             |        |                    |        |          |
| /request/:userId | return users friendRequests | GET    | -                  | userId | string[] |
| /request         | add new friend request      | POST   | userId,recepientId | -      |          |
| /accpet          | accepts friend request      | PUT    | userId,recepientId | -      |          |
| /decline         | decline friend request      | PUT    | -                  | -      |          |
|                  |                             |        |                    |        |          |
| /block/:id       | get user's blocked user     | GET    | -                  | userId |          |
| /block           | block other user            | PATCH  | userId,blockedId   | -      |          |
| /unblock         | unblock other user          | PATCH  | userId,blockedId   | -      |          |

## Groups

| Route         | Description              | Type   | Body                      | Params  | Return |
| ------------- | ------------------------ | ------ | ------------------------- | ------- | ------ |
| /:groupId     | return group by id       | GET    | -                         | groupId |        |
| /user/:userId | remove friend            | GET    |                           | userId  |        |
| /             | add new group            | POST   | userId, name              | -       |        |
| /:groupId     | delete group by id       | DELETE | userId                    | groupId |        |
| /name         | change group's name      | PUT    | groupId, userId, name     | -       |        |
| /addFriend    | add friend to group      | PUT    | groupId, userId, friendId | -       |        |
| /removeFriend | remove friend from group | PUT    | groupId, userId, friendId |         |        |

# Services interfaces

## IFriendsService

- getUsersFriends(userId: string): Promise<IFriend[]>
- removeFriend(userId: string, friendId): Promise<boolean>

## IGroupsService

- addNewGroup(creatorId: string, name: string): Promise<IGroup>
- removeGroup(groupId: string): Promise<boolean>
- getGroup(groupId: string): Promise<IGroup>
- getUsersGroups(userId: string): Promise<IGroup[]>
- addUserToGroup(groupId: string, userId: string): Promise<boolean>
- removeUserFromGroup(groupId: string, userId: string): Promise<boolean>
- updateGroupName(groupId: string, name: string, creatorId: string): Promise<IGroup>

## IBlockUserService

- blockUser(userId: string, blockId: string): Promise<IBlockedUser>
- unblockUser(userId: string, blockId: string): Promise<boolean>
- getUsersBlockedUsers(userId: string): Promise<IBlockedUser[]>
  IGroupsService

## IFriendRequestService

- newFriendRequest(fromId: string, toId: string): Promise<IFriendRequest>
- acceptFriendRequest(fromId: string, toId: string)
- declineFriendRequest(fromId: string, toId: string)
- getUsersFriendRequests(userId: string): Promise<IFriendRequest[]>

---

# Repositories interfaces

## IFriendRepository

- addFriend(userAId: string, userBId: string): Promise<IFriend>
- getUserFriends(userId: string): Promise<IFriend[]>
- deleteFriend(UserAId: string, userBId, string): Promise<number>

## IFriendRequestRepository

- getUsersFriendRequests(userId: string): Promise<IRequest[]>
- addFriendsRequest(fromId: string, toId: string): Promise<IRequest>
- removeFriendsRequest(fromId: string, toId: string): Promise<boolean>
- validateFriendRequestNotExists(userAId: string, userBId: string): Promise<boolean>

## IBlockListRepository

- addBlockToList(blockerId: string, blockedId: string): Promise<boolean>
- removeBlockFromList(blockerId: string, blockedId: string): Promise<boolean>
- getUsersBlockedUsers(userId: string): Promise<IBlockedUser[]>;
- BlockUsersExists(userAId: string, userBId: string): Promise<boolean>

## IGroupsRepository

- addGroup(group: IGroup): Promise<IGroup>
- removeGroup(groupId: string): Promise<number>
- getGroup(groupId: string): Promise<IGroup>
- getUsersGroups(userId: string): Promise<IGroup[]>
- addFriendToGroup(groupId: string, friendId: string): Promise<boolean>
- removeFriendFromGroup(groupId: string, friendId: string): Promise<boolean>
- updateGroup(groupId: string, group: IGroup): Promise<IGroup>
- checkIfNameValid(name: string): Promise<boolean>

# Models

## Group

- id: string
- creatorId: string
- name: string (Unique)
- createdAt: Date

## Friend

- id: string
- userId: string - application user id.
- friendId: string - application user id.

## BlockedUser

- id: string
- blockedId: string
- blockerId: string

## FriendRequest

- id: string
- senderId: string
- recipientId: string
