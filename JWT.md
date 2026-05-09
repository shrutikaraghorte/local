### JWT
JWT (JSON Web Token) is a secure token used for authentication

- JWT  is a secure way to send user information between client and server

## It is mainly used for:

- Authentication (login)
- Authorization (access control)

### Simple Working
1) User logs in
2) Server verifies user
3) Server creates a JWT token
4) Client stores the token
5) Client sends token with every request

note= So user doesn’t need to login again

#### Example
- Apps like Instagram keep you logged in using tokens like JWT
## JWT
- Server gives a token
- Client stores it
- No need for server to remember user
## Session
- Server stores user data
- Client only sends session ID
- Server checks data every time