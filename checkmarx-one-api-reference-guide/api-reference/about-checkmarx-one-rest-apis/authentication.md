# authentication

All Checkmarx One API endpoints require authentication using a JWT (JSON Web Token) access token. Access tokens are obtained via the Authentication API.

## Prerequisites

To invoke the Authentication API, one of the following credential types is required:

*   **API Key** — API keys can be generated through the Checkmarx One web application (UI). For details, refer to [Generating an API Key](https://checkmarx.com/resource/documents/en/34965-68618-generating-an-api-key.html#UUID-f3b6481c-47f4-6cd8-9f0d-990896e36cd6_UUID-39ccc262-c7cb-5884-52ed-e1692a635e08).

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><p>Whenever you update your Checkmarx One license (e.g., adding a new scanner) all existing API Keys become invalid. You will need to generate new API Keys to replace those that are used in your integrations and plugins.</p></div>
* **OAuth2 Client Credentials** — OAuth2 clients can be configured through the Checkmarx One web application (UI). For details, refer to [Creating an Oauth2 Client](https://checkmarx.com/resource/documents/en/34965-188033-creating-an-oauth-client-for-checkmarx-one-integrations.html).

## Permissions

* **API Key** — The access token inherits whichever roles (permissions) are assigned to the user who generates the API Key. Therefore, make sure that you are using an account with the appropriate permissions.
* **Oauth2 Client** — The access token inherits whichever roles (permissions) are assigned to the OAuth2 Client.

The minimum required roles (permissions) for running an end-to-end flow of scanning a project and viewing results are the out-of-the-box composite role `ast-scanner` as well as the IAM role `default-roles`, see [Managing Roles](https://checkmarx.com/resource/documents/en/34965-68603-managing-roles.html).
