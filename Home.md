## Welcome to the jwt-auth WordPress Plugin Community Wiki!

We are collecting helpful tips and tutorials from everyone here.  If you resolved a question or want to share an integration example with others, please add it here. 🙌 

## How does the JWT flow with refresh tokens work overall?

The JWT access token flow with the refresh tokens is:

1. Send a request to `/token` with username and password to get a JWT access token (in response body) and refresh token (as cookie).
1. Send requests to any endpoints passing JWT access token as `Authorization` bearer token.
1. If JWT expired, send a request to `/token` with refresh token as cookie (instead of username and password) to get a new JWT access token.
1. If refresh token expired, send a request to `/token/refresh` with refresh token as cookie to get a new refresh token (cookie).
