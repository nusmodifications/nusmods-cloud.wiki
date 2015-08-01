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
  - semester
- Return 204 no_content

GET /<nusnetId>/timetable
- Params:
  - semester
- Returns:
  - {
    "semester": <semester>,
    "queryString": <queryString>
  }

GET /<nusnetId>/friendsTimetable
- Params: 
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
        "semester": <semester>,
        "queryString": <queryString>
      }
    }
  ]

POST /<nusnetId>/addFriend
- Params:
  - friendNusnetId
- Returns:
  - 204 no_content

POST /<nusetId>/unfriend
- Params: 
  -friendNusnetId
- Returns:
  - 204 no_content

GET /<nusnetId>/pendingInvitations
- Desc:
  - Returns the list of people that the user has request to add but not yet get approved.
- Returns:
  - [
    <nusnetId>
  ]

GET /<nusnetId>/pendingRequests
- Desc:
  - Returns the pending requests received.
- Returns:
  - [
    {
      "nusnetId": <nusnetId>,
      "name": <name>
    }
  ]

POST /<nusnetId>/acceptRequest
- Params: 
  - friendNusnetId
- Returns: 204 no_content

POST /<nusnetId>/rejectRequest
- Params:
  - friendNusnetId
- Returns: 204 no_content
```