For now we will document the APIs here. Could eventually invest time in proper API documentation tools.

## API Endpoints & HTTP Requests


## HTTPie example requests


### Health check
```
http GET http://localhost:8080/health
```


### Creating a blog post
```
http POST http://localhost:8080/blog/post/create id:=1 post_id="post_id_mikey" title="My First Post" body="This is the body of my first post."
```

### Getting a blog post
```
http GET http://localhost:8080/blog/post/retrieve/1
```

```
http GET http://localhost:8080/blog/post/get/all
```

### Getting a blog post by post_id

```
http GET http://localhost:8080/blog/post/retrieve/post-id/<post_id>
```

### Updating a blog post
```
http PUT http://localhost:8080/blog/posts/update/post_id_mikey id:=1 post_id="post_id_mikey" title="Updated Title" body="This is the updated body."```
```

### Deleting a blog post
```
http DELETE http://localhost:8080/blog/post/single/1
```

### Deleting all blog posts
```
http DELETE http://localhost:8080/blog/post/all
```

### Deleting all blog posts with a response body
```
http DELETE http://localhost:8080/blog/posts/all/message
```

### Deleting a single blog post based on post_id
```
http DELETE http://localhost:8080/blog/post/single/{post_id}
```