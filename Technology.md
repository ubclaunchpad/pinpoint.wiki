### Backend

Two Golang services, interacting with each other over gRPC:
- `core`, a gRPC server that handles the vast majority of application logic (including databases, sending emails, etc.)
- `gateway`, an HTTP RESTful API service that handles simple authentication and exposes `core` functionality

### Frontend

- `frontend`, a ReactJS web application
- `client`, a JavaScript client library for the Pinpoint `gateway`