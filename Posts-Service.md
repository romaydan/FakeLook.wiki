# Despcription
      this service handles the management of the users posts. 
***

# Routes
### /posts
- #### GET - /all?circleId
      returns all the posts related to a social circle.
- #### POST - /upload
uploads a new post.
- #### DELETE - /delete?postId
      removes a post using the post id, only if it is the post's owner.
- #### PUT - /update/tags?postId
      updates the tags list of the supplied post.
- #### PUT - /update/friends?postId
      updates the friends list of the supplied post.
- #### PUT - /like/add?postId
      adds a like to the supplied post.
- #### PUT - /like/remove?postId
      removes the like to the supplied post.
- #### Description

***

# Services interfaces
## IPostDeliverService
> responsible to retrieve posts with all accompanying data
- getAllPosts(): Promise<IPost[]>
- getFilteredPosts(friendsFilter?: string[], tagsFilter?: string[]): Promise<IPost[]>
- getPostDataById(postId: string): Promise<IPost>

## IPostManagerService
> responsible for the management of posts (add, delete, update)
- addPost(post: IPost): Promise<string>
- updatePostTags(postId: string, tags: ITag[]): Promise<boolean>
- updatePostUserTags(postId: string, tags: IUserTag[]): Promise<boolean>
- addLikeToPost(userId: string, postId: string): Promise<boolean>
- removeLikeToPost(userId: string, postId: string): Promise<boolean>
- removePost(postId): Prmoise<boolean>
- updatePost(post: IPost): Promise<boolean>

***

# Repostiories interfaces
## IPostRepository
> responsible for querying the database for posts table.
- addPost(post: IPost): Promise<IPost>;
- getAllPosts(circleId: string): Promise<IPost[]>;
- getFilteredPosts(friendsFilter: string[], tagFilter: string[]): Promise<IPost[]>
- updatePostTags(postId: string, tags: ITag[]): Promise<boolean>
- updatePostUserTags(postId: string, tags: IUserTag[]): Promise<boolean>
- addLikeToPost(userId: string, postId: string): Promise<boolean>
- removeLikeToPost(userId: string, postId: string): Promise<boolean>
- removePost(postId): Prmoise<boolean>
- updatePost(post: IPost): Promise<boolean>

***

# Models
## Post
- id: string (PK)
- imageUrl: string 
- location: Geo
- textContent: string
- showTo : enum (All, FollowersOnly)

#### Post relationships
- Tags: many to many
- UserTag: 1 to many
- Like: 1 to many  
- Comment: 1 to many

## Tag
- id: string
- content: string

## UserTag
- id: string (PK)
- userId: string
- postId: (PK)

## Like
- id: string (PK)
- postId: string (FK)
- userId: string

## Comment
- id: string (PK)
- textContent: string
- userId: string
- postId: (FK)