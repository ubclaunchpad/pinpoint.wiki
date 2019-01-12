```
api.pinpoint.com/status

api.pinpoint.com/user
   POST - /create {email, name, password}
   POST - /login {email, password}
   POST - /verify {token}
   GET  - ?email=email

api.pinpoint.com/club/clubName
   POST - /create {name, description} 
   GET  - /overview
      -/period/periodName
          POST - /create {name, clubID}
          GET  - /?clubID=id
          GET  - /applicant?applicantID=id, email=email
          POST - /tag/create { eventID, name, applicantID, clubID}
          GET  - /tag?applicantID=id, eventID=id, clubID=id
               -/event 
                    POST - /create {name, clubID}
                    GET  - ?eventID=id, clubID=id
                    PUT  - /submit {...}

    