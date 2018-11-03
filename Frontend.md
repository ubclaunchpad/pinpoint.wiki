```bash
pinpoint.com
pinpoint.com/login
pinpoint.com/reset

# user paths - requires login
pinpoint.com/me/clubs
pinpoint.com/me/...

# club paths - public
pinpoint.com/${CLUBNAME} # show period create and club management links for logged in users
pinpoint.com/${CLUBNAME}/forms/${PERIOD_ID} # show event create for logged in users
pinpoint.com/${CLUBNAME}/forms/${PERIOD_ID}/${EVENT_ID} # this could be require login or not

# club paths - requires exec login
pinpoint.com/${CLUBNAME}/applicants
pinpoint.com/${CLUBNAME}/...
```