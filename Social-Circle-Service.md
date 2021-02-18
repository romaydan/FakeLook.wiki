# Description

***

# Routes

***

# Service interfaces

***

# Repositories interfaces

***

# Models
## SocialCircle
- id: string
- creatorId: string
- name: string

#### SocialCircle relationships 
- CircleFriend - 1 to many

## CircleFriend
- id: string
- cicleId: string
- friendId: string - application user id

## FriendShip
- id: string - application user id
- friendId - application user id

## BlockedUser
- id: string
- userId: string
- blockedUserId: string
