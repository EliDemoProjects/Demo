# All Scanners Results

Get detailed results for each of the scanners that ran in a specific scan (by scan ID). This API returns full details about each vulnerability detected, including vulnerability details, history, compliance, affected nodes etc.

Results from the following scanners are included in the results: **SAST**, **SCA**, **IaC Security** (`kics`), **Container Security** (`containers`), **Secret Detection** (`sscs-secret-detection`), **Scorecard** (`sscs-scorecard`) and **AI Supply Chain** (`aisc`).

### Workflow

1. Use `POST /api/scans` to create a scan, generating a “scan id”.
2. Use the “scan id” with `GET /api/results` to get the results of that SAST scan.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
