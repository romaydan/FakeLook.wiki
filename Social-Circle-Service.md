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
