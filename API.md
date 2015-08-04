**IMPORTANT**: All the endpoints except `users/auth` needs to have a `Authorization` header which contains the `accessToken` of the user.

## POST /users
##### Params:
* `nusnetId`
* `ivleToken`

##### Description:
Hits IVLE /Validate to verify validity of ID and token
##### Returns:
```
{
  "type": "userProfile",
  "data": {
    "nusnetId": "a123456",
    "name": "LIU XINAN",
    "email": "xinan@u.nus.edu",
    "gender": "Male",
    "faculty": "School of Computing",
    "firstMajor": "Computer Science (Hons)",
    "secondMajor": "",
    "matriculationYear": "2014",
    "accessToken": "45DBikFa39rVqNDzycy/t5VO5pxJTacCuuDya0On054="
  }
}
```


## GET /users/:nusnetId
#### Returns:
```
{
  "type": "userProfile",
  "data": {
    "nusnetId": "a0123456",
    "name": "LIU XINAN",
    "email": "xinan@u.nus.edu",
    "gender": "Male",
    "faculty": "School of Computing",
    "firstMajor": "Computer Science (Hons)",
    "secondMajor": "",
    "matriculationYear": "2014",
    "accessToken": "45DBikFa39rVqNDzycy/t5VO5pxJTacCuuDya0On054="
  }
}
```

## GET users/:nusnetId/timetables
#### Returns:
```
{
  "type": "timetables",
  "data": [
    {
      "semester": "2015-2016/sem1",
      "lessons": "CS3230[LEC]=2&CS3244[LEC]=1&CS3244[TUT]=2&CS3216[LEC]=1&CS3216[TUT]=1&CS2106[LAB]=2&CS2106[LEC]=1&CS2106[TUT]=8&CS2102[LEC]=1&CS2102[TUT]=10&CS2309[LEC]=1&CS2309[TUT]=1&CP3200="
    },
    {
      "semester": "2015-2016/sem2",
      "lessons": ""
    }
  ]
}
```

## POST users/:nusnetId/timetables
#### Params:
* `semester`
* `lessons`

#### Returns:
```
{
  "type": "timetable",
  "data": {
    "semester": "2015-2016/sem1",
    "lessons": "CS3230[LEC]=2&CS3244[LEC]=1&CS3244[TUT]=2"
  }
}
```

## GET /users/:nusnetId/timetables/*semester
#### Returns:
```
{
  "type": "timetable",
  "data": {
    "semester": "2015-2016/sem1",
    "lessons": "CS3230[LEC]=2&CS3244[LEC]=1&CS3244[TUT]=2"
  }
}
```

## GET /:nusnetId/friends
#### Returns:
```
{
  "type": "friendships",
  "data": {
    "friends": [
      {
        "nusnetId": "a1234567",
        "name": "LIU XINAN",
        "email": "xinan@u.nus.edu",
        "gender": "Male",
        "faculty": "School of Computing",
        "firstMajor": "Computer Science (Hons)",
        "secondMajor": "",
        "matriculationYear": "2014",
      }
    ],
    "outgoingRequests": [
      {
        "nusnetId": "a0123456"
      }
    ],
    "incomingRequests": [
      {
        "nusnetId": "a0987654",
        "name": "Tay Yang Shun",
        "email": "yang.shun@u.nus.edu",
        "gender": "Male",
        "faculty": "School of Computing",
        "firstMajor": "Computer Science (Hons)",
        "secondMajor": "",
        "matriculationYear": "2010",
      }
    ]
  }
}
```

## POST /:nusnetId/friends
#### Params:
* friendNusnetId

#### Returns:
If adding a friend:
```
{
  "type": "outgoingRequest",
  "data": {
    "nusnetId": "a0123456"
  }
}
```
If accepting a request:
```
{
  "type": "friendProfile",
  "data": {
    "nusnetId": "a1234567",
    "name": "LIU XINAN",
    "email": "xinan@u.nus.edu",
    "gender": "Male",
    "faculty": "School of Computing",
    "firstMajor": "Computer Science (Hons)",
    "secondMajor": "",
    "matriculationYear": "2014",
  }
}
```

## DELETE /:nusnetId/friends/:friendNusnetId
#### Returns:
If rejecting a request:
```
{
  "type": "rejected"
}
```
If cancelling a request:
```
{
  "type": "cancelled"
}
```
If deleting a friend:
```
{
  "type": "deleted"
}
```

## Not implemented yet:
```
GET /<nusnetId>/friends/timetable
- Params: 
  - year (e.g. '2015-2016')
  - semester
- Returns:
  - [
    {
      "nusnetId": <nusnetId>,
      "name": <name>,
      "email": <email>,
      "gender": <gender>,
      "faculty": <faculty>,
      "firstMajor": <firstMajor>,
      "secondMajor": <secondMajor>,
      "matriculationYear": <matriculationYear>,
      "timetable": {
        "year": <year>,
        "semester": <semester>,
        "queryString": <queryString>
      }
    }
  ]

POST /<nusnetId>/friends/add
- Params:
  - friendNusnetId
- Returns:
  - 204 no_content

POST /<nusetId>/friends/remove
- Params: 
  -friendNusnetId
- Returns:
  - 204 no_content

GET /<nusnetId>/friends/pending_sent_requests
- Desc:
  - Returns the list of people that the user has invited to add but not yet approved.
- Returns:
  - [
    {
      "nusnetId": <nusnetId>,
    }
  ]

GET /<nusnetId>/friends/pending_received_requests
- Desc:
  - Returns the pending requests received.
- Returns:
  - [
    {
      "nusnetId": <nusnetId>,
      "name": <name>
    }
  ]

POST /<nusnetId>/friends/accept_request
- Params: 
  - friendNusnetId
- Returns: 204 no_content

POST /<nusnetId>/friends/reject_request
- Params:
  - friendNusnetId
- Returns: 204 no_content
```