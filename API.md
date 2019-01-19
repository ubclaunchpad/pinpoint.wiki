```
api.pinpoint.com/status

api.pinpoint.com/user
   POST - /create {email, name, password}
   POST - /login {email, password}
   POST - /verify {token}
   GET  - ?email=email

api.pinpoint.com/club
   POST - /create {name, description} 

api.pinpoint.com/club/<clubName>
   GET  - /overview
        - /period/
          POST - /create {name, clubID}
        - /period/<periodName>
          GET  - /
          GET  - /applicant?applicantID=id, email=email
          POST - /tag/create { eventID, name, applicantID, clubID}
          GET  - /tag?applicantID=id, eventID=id, clubID=id
               - /event 
                    POST - /create {name, clubID}
                    GET  - ?eventID=id, clubID=id
                    PUT  - /submit {...}

    