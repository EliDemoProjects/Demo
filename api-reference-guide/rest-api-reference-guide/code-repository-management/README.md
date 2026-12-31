# Code Repository Management

## Code Repository Management

## Overview

These APIs are used to retrieve and update data about the Code Repository integrations configured in your Checkmarx One account.

#### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

#### Code Repository Management Endpoints Summary

| API                         | Method | Endpoint                 | Description                                                                                      |
| --------------------------- | :----: | ------------------------ | ------------------------------------------------------------------------------------------------ |
| Retrieve list of SCMs       |   GET  | `/v2/scms`               | Retrieve a list of SCMs integrated with your tenant account                                      |
| Retrieve SCM projects       |   GET  | `/scms/{scmId}/projects` | Retrieve a list of Checkmarx One projects associated with a specific code repository integration |
| Retrieve protected branches |   GET  | `/protected-branches`    | Retrieve protected branches in a Checkmarx One code repository project configuration.            |
| Add protected branches      |  POST  | `/protected-branches`    | Add protected branches to a Checkmarx One code repository project configuration.                 |
| Delete protected branches   | DELETE | `/protected-branches`    | Delete protected branches from a Checkmarx One code repository project configuration.            |
| Replace protected branches  |   PUT  | `/protected-branches`    | Replace protected branches in a Checkmarx One code repository project configuration.             |
