**IMPORTANT**: For all the endpoints matching `/<nusnetId>/*`, have to make sure that the NUSMods token belongs to the user with nusnetId!


## GET /auth
##### Params:
* `nusnetId`
* `ivleToken`

##### Description:
Hits IVLE /Validate to verify validity of ID and token
##### Returns:
```
{
  "userProfile": {
    "nusnetId": "a0130195",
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


## GET /users/profile
#### Headers:
* `nusnetId`
* `accessToken`

#### Returns:
```
{
  "userProfile": {
    "nusnetId": "a0130195",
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

## POST /timetables/save
#### Params:
* `semester`
* `lessons`

#### Returns:
```
{
  "timetable": {
    "semester": "2015-2016/sem1",
    "lessons": "CS3230[LEC]=2&CS3244[LEC]=1&CS3244[TUT]=2"
  }
}
```




```
## GET /timetables
#### Params:
* semester
#### Returns:
```
{
  "timetable": {
    "semester": "2015-2016/sem1",
    "lessons": "CS3230[LEC]=2&CS3244[LEC]=1&CS3244[TUT]=2"
  }
}
```

## Not implemented yet:
```
GET /<nusnetId>/friends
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
    }
  ]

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