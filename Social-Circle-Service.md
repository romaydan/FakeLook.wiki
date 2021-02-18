# Description

***

# Routes
### /friends
#### POST /request
request to be friends with another user
#### PUT /response
response to friend request from another user.
#### GET /all
returns all the user's friends
#### POST /block
block another user

### /groups
#### GET /all
returns all the user's groups
#### POST /create
create a new group
#### DELETE /remove?groupId
remove a group
#### GET /:groupId/friends
get all the friends associated with this group
#### PUT /:groupId/friends/add
add friends to the group
#### PUT /:groupId/friends/remove
remove friends from the group

***

# Services interfaces
IFriendsService

***

# Repositories interfaces
## IFriendRepository
- addFriend(userAId: string, userBId: string): Promise<IFriend>
- removeFriend(UserAId: string, userBId, string): Promise<boolean>
- getUserFriends(userId: string): Promise<IFriend[]>

## IFriendRequestRepository
- getAllUserRequests(userId: string): Promise<IRequest[]>
- addFriendsRequest(fromId: string, toId: string): Promise<IRequest>
- removeFriendsRequest(fromId: string, toId: string): Promise<boolean>
- isRequest(userAId: string, userBId: string): Promise<boolean>

## IBlockListRepository
- addBlockToList(blockerId: string, blockedId: string): Promise<boolean>
- removeBlockFromList(blockerId: string, blockedId: string): Promise<boolean>
- isUserBlockedBy(userAId: string, userBId: string): Promise<boolean>
***

# Models
## SocialCircle
- id: string
- creatorId: string
- name: string (Unique)
- createdAt: Date

#### SocialCircle relationships 
- Friend- many to many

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
- fromId: string
- toId: string