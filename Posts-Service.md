# Despcription


#Routes
## /posts
- ### GET - /all?circleId
returns all the posts related to a social circle.
- ### POST - /upload
uploads a new post.
- ### DELETE - /delete?postId
removes a post using the post id, only if it is the post's owner.
- ### PUT - /update/tags?postId
updates the tags list of the supplied post.
- ### PUT - /update/friends?postId
updates the friends list of the supplied post.

#Services interfaces


#Repostiories interfaces
IPostRepository
