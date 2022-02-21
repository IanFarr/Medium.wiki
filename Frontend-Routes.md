## Organization for Frontend Components:
- Root
    - App
        - `NavSidebar` 
            - `NavLinks`
            - `CurrentUserBlurb`
        - [ Main Component ]

----

The following routes will be defined in the `App` Component, and will render the components as the `[Main Component]` above. The `NavSideBar` and `RightBar` components are not rendered for the `/` or `/login` routes.

## If not logged in:

- `/` 
    - `SplashContent`
        - `LoginHeader`
        - `JoinPrompt`
- `/login`
    - `LoginForm`

----

## Either: 
- `/articles`
    - `ArticlesIndex`
        - `ArticlesIndexItem`
- `/users/:userId`
    - `ProfileBanner`
    - `UserInfo`
    - `ProfileTabs`
        - `ArticlesIndex`
            - `ArticlesIndexItem`
- `/articles/:articleId`
    - `ArticleDetails`
    - `CommentIndex`
        - `CommentIndexItem`
- `/comments/:commentId`
    - `ParentArticleDetails`
    - `CommentDetails`
    - `CommentsIndex`
        - `CommentsIndexItem`  

## If logged in:
- `/` (exact)
    - Redirects to `/home`
- `/home`
    - `ArticlesIndex`
        - `ArticleIndexItem`


## Modals:
- signup
- settings
- post
- profileDetails