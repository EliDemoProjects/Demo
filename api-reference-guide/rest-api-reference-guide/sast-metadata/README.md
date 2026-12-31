# SAST Metadata

These APIs get detailed information about how a SAST scan was run, and manage the file exclusion configuration used by SAST scans.

## Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

## Endpoints Summary

The following is a list of Checkmarx One APIs that relate to SAST Metadata:

## SAST Metadata & Metrics Endpoints Summary

| API                                         | Method | Endpoint                                              | Description                                                                                                                                                                          |
| ------------------------------------------- | ------ | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **SAST Metadata**                           |        |                                                       |                                                                                                                                                                                      |
| GET Scan Metadata                           | GET    | /api/sast-metadata/                                   | Get SAST scanner metadata for one or more scans.                                                                                                                                     |
| GET (Specific) Scan Metadata                | GET    | /api/sast-metadata/{scan-id}                          | Get SAST scanner metadata for a specific scan.                                                                                                                                       |
| GET Previous Scans                          | GET    | /api/sast-metadata/previous-scans                     | Get the previous scan for each of the specified scans in a project.                                                                                                                  |
| GET Engine Version                          | GET    | /api/sast-metadata/engine-version                     | Get the scanner engine version used for each of the specified scans.                                                                                                                 |
| **SAST Metrics**                            |        |                                                       |                                                                                                                                                                                      |
| GET (Specific) Scan Metadata Metrics        | GET    | /api/sast-metadata/{scan-id}/metrics                  | Get the SAST scanner metrics for the specified scan. This includes info about memory usage as well as aggregated statistics for succesfully scanned items (broken down by language). |
| **File Exclusion Config**                   |        |                                                       |                                                                                                                                                                                      |
| GET Default File Exclusion Configuration    | GET    | /api/sast-metadata/default-file-exclusion-config      | Get the default file exclusion configuration.                                                                                                                                        |
| GET Tenant File Exclusion Configuration     | GET    | /api/sast-metadata/file-exclusion-config              | Get the file exclusion configuration set for the tenant.                                                                                                                             |
| PATCH Tenant File Exclusion Configuration   | PATCH  | /api/sast-metadata/file-exclusion-config              | Update the file exclusion configuration set for the tenant.                                                                                                                          |
| GET Project File Exclusion Configuration    | GET    | /api/sast-metadata/{project-id}/file-exclusion-config | Get the file exclusion configuration of a project.                                                                                                                                   |
| PATCH Project File Exclusion Configuration  | PATCH  | /api/sast-metadata/{project-id}/file-exclusion-config | Update the file exclusion configuration of a project.                                                                                                                                |
| DELETE Project File Exclusion Configuration | DELETE | /api/sast-metadata/{project-id}/file-exclusion-config | Remove the project-level override so the project inherits the tenant configuration.                                                                                                  |

## Workflow

1. Use `POST /api/scans` to run a scan.
2. Use the scan ID with `GET /api/sast-metadata` to get the metadata of that scan. You can include more than one scan ID in your request.
3. Use the scan ID with `GET /api/sast-metadata/{scan-id}/metrics` to get the metrics of that scan.
