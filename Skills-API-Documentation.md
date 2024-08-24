For now we will document the APIs here. Could eventually invest time in proper API documentation tools.

## API Endpoints & HTTP Requests


## HTTPie example requests


### Health check
```
http GET http://localhost:8080/health
```

### Creating a skill
```
http POST http://localhost:8080/blog/skill/create id:=1 skill_id="skill_id_1" skill_name="Python" body="Some comments about the skill"
```

### Getting a skill based on id
```
http GET http://localhost:8080/blog/skill/retrieve/1
```

### Getting all skills
```
http GET http://localhost:8080/blog/skill/get/all
```

### Getting a skill by skill_id

```
http GET http://localhost:8080/blog/skill/create/<skill_id>
```

### Updating a skill by skill_id
```
http PUT http://localhost:8080/blog/skill/update/skill_id_mikey id:=1 skill_id="skill_id_1" skill_name="Updated Title" body="This is the updated body."
```

### Deleting a skill by id
```
http DELETE http://localhost:8080/blog/skill/single/1
```

### Deleting all skill with a response body
```
http DELETE http://localhost:8080/blog/skill/all
```

### Deleting a single blog skill based on skill_id
```
http DELETE http://localhost:8080/blog/skill/single/{skill_id}
```