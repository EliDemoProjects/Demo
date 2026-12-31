# SAST Results Summary

These APIs enable you to get aggregated data about SAST vulnerabilities identified in the Projects in your account. If you would like to get detailed info about individual SAST vulnerabilities that were detected, use SAST Results.

> These APIs replace the `/scan-summary` endpoints, which have been deprecated.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

### Results Summary Endpoints

| API                                                    | Method | Endpoint                                 | Description                                                                                                                                                                                                                             |
| ------------------------------------------------------ | ------ | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Retrieve aggregated summary of SAST results            | GET    | /api/sast-scan-summary/aggregate         | Get summary of aggregated SAST results for the specified scan. You can customize the groupings and filters. An AND operator is applied between filters, and an OR operator is applied to multiple values for each filter.               |
| Retrieve aggregated summary of SAST results comparison | GET    | /api/sast-scan-summary/compare/aggregate | Get summary of aggregated SAST results for the comparison between two scans. You can customize the groupings and filters. An AND operator is applied between filters, and an OR operator is applied to multiple values for each filter. |
