## Welcome to the jwt-auth WordPress Plugin Community Wiki!

We are collecting helpful tips and tutorials from everyone here.  If you resolved a question or want to share an integration example with others, please add it here. 🙌 

## How does the JWT flow with refresh tokens work overall?

The JWT access token flow with the refresh tokens is:

1. Send a request to `/token` with username and password to get a JWT access token (in response body) and refresh token (as cookie).
1. Send requests to any endpoints passing JWT access token as `Authorization` bearer token.
1. If JWT expired, send a request to `/token` with refresh token as cookie (instead of username and password) to get a new JWT access token.
1. If refresh token expired, send a request to `/token/refresh` with refresh token as cookie to get a new refresh token (cookie).

## How to install the jwt-auth plugin development version from GitHub

To install from source using a ZIP archive:

1. Go to the [jwt-auth plugin repository](https://github.com/usefulteam/jwt-auth) page.
1. Click the dropdown button _"Code"_, select the tab _"Local"_, and click _"Download ZIP"_.
1. Upload the ZIP file into the `wp-content` folder of your WordPress site and extract it.
1. Rename the extracted plugin folder into `jwt-auth`.
1. Delete the ZIP file.
1. Open a terminal, change into the plugin folder `wp-content/jwt-auth` and install dependencies using [Composer](https://getcomposer.org/download/) by running the command:
    ```sh
    composer install --no-dev
    ```
