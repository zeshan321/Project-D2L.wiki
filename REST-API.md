# Course data:

`http://159.203.7.227:8080/data?user=USERNAME&pass=PASSWORD&type=course`

If the request succeeds, the server returns the HTTP 200 OK status code along with any metadata:
```json
{
  "data": [
    {
      "name": "Course name",
      "ID": "Course ID"
    },
    {
      "name": "Course name",
      "ID": "Course ID"
    }
  ],
  "status": "success"
}
```

# Content data:

`http://159.203.7.227:8080/data?user=USERNAME&pass=PASSWORD&type=content&courseid=COURSEID`

Requires course ID.

If the request succeeds, the server returns the HTTP 200 OK status code along with any metadata:
```json
{
  "data": [
    {
      "name": "Content name",
      "subContent": ["Sub content"]
    },
    {
      "name": "Content name",
      "subContent": ["Sub content"]
    }
  ],
  "status": "success"
}
```

# Locker data:

`http://159.203.7.227:8080/data?user=USERNAME&pass=PASSWORD&type=locker&linkpreview=TRUE OR FALSE`

Requires linkpreview. True or false.

If the request succeeds, the server returns the HTTP 200 OK status code along with any metadata:
```json
{
  "data": [
    {
      "name": "File name",
      "link": "File link"
    },
    {
      "name": "File name",
      "link": "File link"
    }
  ],
  "status": "success"
}
```

# Notification data:

`http://159.203.7.227:8080/data?user=USERNAME&pass=PASSWORD&type=notifications&courseid=COURSEID`

Requires course ID? D2L requires a course id for notifications but still works without it. You can put a random number if needed.

If the request succeeds, the server returns the HTTP 200 OK status code along with any metadata:
```json
{
  "data": [
    {
      "date": "Notification date",
      "title": "Notification title",
      "desc": "Notification desc"
    },
    {
      "date": "Notification date",
      "title": "Notification title",
      "desc": "Notification desc"
    }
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


