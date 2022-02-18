# State Shape

```
{
    entities: {
        users: {
            id:
            email:
            username:
            name:
            bio:
            authoredArticles: []
            commentedArticles: []
            followedWriters: []
            likedArticles: []
        },
	articles: {
            id:
            body:
            authorId:
            likeIds: []
            commentIds: []
        },
        comments: {
            id:
            body:
            authorId:
            likeIds: []
            commentIds: []
        },
        follows: {
            id:
            followerId:
            followeeId:
        },
        likes: {
            id:
            likerId:
            likedId:
        },
    },
    session: {
	currentUser: 1
    },
    ui: {
	modalOpen: true
    },
    errors: {
	userErrors: [],
	sessionErrors: [],
	postErrors: []
    }
}