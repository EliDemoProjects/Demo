# Authentication

This API is used to generate a JWT (JSON Web Token) access token for authenticating with all Checkmarx One APIs.

### Token Lifetime

* Access token: valid for **30 minutes** (default)

***

## Token Acquisition Methods

You can generate an access token using one of the following methods:

### API Key \[or Refresh Token]

Use this method if you have:

* an API key from the Checkmarx One portal, or
* a refresh token from a previous authentication response

After the initial request, you can use the returned **refresh\_token** to obtain new access tokens.

> API keys can be generated through the Checkmarx One web application (UI). For details, refer to [Generating an API Key](https://checkmarx.com/resource/documents/en/34965-68618-generating-an-api-key.html#UUID-f3b6481c-47f4-6cd8-9f0d-990896e36cd6_UUID-39ccc262-c7cb-5884-52ed-e1692a635e08).

***

### OAuth2 Client Credentials

Use this method if you have an OAuth2 client configured.

* Requires `client_id` and `client_secret`

> OAuth2 clients can be configured through the Checkmarx One web application (UI). For details, refer to [Creating an Oauth2 Client](https://checkmarx.com/resource/documents/en/34965-188033-creating-an-oauth-client-for-checkmarx-one-integrations.html).

***

## Workflow

1. Generate an access token using the Authentication API.
2. Use the access token to authenticate all Checkmarx One API requests.
3. Reuse the token until it expires.
4. You can use the refresh token to obtain a new access token when needed.
