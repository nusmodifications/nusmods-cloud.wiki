**IMPORTANT**: For all the endpoints matching `/<nusnetId>/*`, have to make sure that the NUSMods token belongs to the user with nusnetId!

```
GET /auth
- Params:
  - nusnetId
  - ivleToken
- Desc:
  - Hits IVLE /Profile_View to verify validity of ID and token
- Returns:
  - {
    nusmodsToken: <token>    
  }

GET /<nusnetId>/profile
- Headers:
  - nusmodsToken
- Returns:
  - {
      "nusnetId": <nusnetId>,
      "name": <name>,
      "email": <email>,
      "gender": <gender>,
      "faculty: <faculty>,
      "firstMajor": <firstMajor>,
      "secondMajor: <secondMajor>,
      "matriculationYear": <matriculationYear>,
    }

PUT /<nusnetId>/timetable
- Params:
  - queryString
  - year (e.g. '2015-2016')
  - semester
- Return 204 no_content

GET /<nusnetId>/timetable
- Params:
  - year (e.g. '2015-2016')
  - semester
- Returns:
  - {
    "year": <year>,
    "semester": <semester>,
    "queryString": <queryString>
  }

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
      "name": <name>,
      "created_at": "2015-08-02T08:48:00+0000"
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

POST /<nusnetId>/friends/cancel_request
- Description:
  - Cancel a friend request that has been sent out
- Params:
  - friendNusnetId
- Returns: 204 no_content
```