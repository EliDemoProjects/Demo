# Custom States

## Custom States

## Overview

Custom states are states that are created for use in your tenant account. Once created, they can be applied to risks that are identified in your projects. These states are in addition to the out-of-the-box states (e.g., To Verify, Not Exploitable etc.) provided by Checkmarx.

These APIs are used to manage custom states.

### Permissions

Only users with the required permissions can apply custom states to vulnerabilities. A new 'dynamic' permission is created for each new custom state. These permissions can be granted to users, groups and OAuth clients.

> `ast-admin` users have permission to apply **all** custom states.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
