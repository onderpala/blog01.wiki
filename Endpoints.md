All endpoints are listed here.


### /articles GET

- Retrieve last articles
- returns articleList

### /article/[’article-slug’] GET

- Retrieve an article and hitcount()
- returns article

### /article/[’article-slug’] POST

- Create Comment on article
- returns 1 or 0

### /like/[uuid] GET

- like an object (could be **article** or **comment**)
- if client is already liked then unlike it.
- returns 1 or 0

### /categories GET

- Retrieve all active categories
- returns [category]

### /most-liked-article GET

- Retrieve most liked article
- returns previewArticle

### /most-visited-article GET

- Retrieve most visited article
- returns previewArticle

### /search GET

- Retrieve all articles associated to the given “search” prop
- returns articleList

Props:

search: 

### /last-three-comments GET

- Retrieve last three comments ordered by date
- returns [comment, comment]

### /category/[’slug’] GET

- Retrieve all articles associated to the category
- return articleList