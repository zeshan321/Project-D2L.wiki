# Course data:

`http://159.203.7.227:8001/data?user=USERNAME&pass=PASSWORD&type=course`

If the request succeeds, the server returns the HTTP 200 OK status code along with any metadata:
```json
{
  "data": [
    "{\"name\":\" COURSE NAME\",\"ID\":\"COURSE ID\"}",
    "{\"name\":\" COURSE NAME\",\"ID\":\"COURSE ID\"}"
  ],
  "status": "success"
}
```

# Content data:

`http://159.203.7.227:8001/data?user=USERNAME&pass=PASSWORD&type=content&courseid=COURSEID`

Requires course ID.

If the request succeeds, the server returns the HTTP 200 OK status code along with any metadata:
```json
{
  "data": [
    "{\"name\":\"COURSE CONTENT\",\"subContent\":[\"SUB-CONTENT\"]}",
    "{\"name\":\"COURSE CONTENT\",\"subContent\":[\"SUB-CONTENT\"]}"
  ],
  "status": "success"
}
```

# Locker data:

`http://159.203.7.227:8001/data?user=USERNAME&pass=PASSWORD&type=locker&linkpreview=TRUE OR FALSE`

Requires linkpreview. True or false.

If the request succeeds, the server returns the HTTP 200 OK status code along with any metadata:
```json
{
  "data": [
    "{\"name\":\"FILE NAME\",\"link\":\"FILE LINK\"}",
     "{\"name\":\"FILE NAME\",\"link\":\"FILE LINK\"}"
  ],
  "status": "success"
}
```

# Errors

If the request fails, the server returns the HTTP 200 OK status code along with any metadata:
```json
{
  "data": "Invalid login exception",
  "status": "failed"
}
```
This means that the username or password is incorrect.

```json
{
  "data": "Invalid type or missing parameters",
  "status": "failed"
}
```
This means that the type does not exist or you are missing a parameter that is required.


