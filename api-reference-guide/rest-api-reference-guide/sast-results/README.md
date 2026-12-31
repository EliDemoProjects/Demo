# SAST Results

Get comprehensive results for each of the vulnerabilities detected in a specific SAST scan (by scan ID). This API returns full details about each vulnerability detected, including vulnerability details, history, compliance, affected nodes etc. You can also compare results for two different scans.

> In order to view notes added to a result predicate, you need to submit `notes` in the `include-columns` parameter.

> If you would like to get the SAST results together with results from the other scanners run on the scan, use `GET /api/results`.

### Workflow

1. Use `POST /api/scans` to create a scan (specifying to run the SAST scanner), generating a “scan id”.
2. Use the “scan id” with `GET /api/sast-results` to get the results of that SAST scan.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

### SAST Scan Results Endpoints Summary

| API                        | Method | Endpoint              | Description                                                     |
| -------------------------- | :----: | --------------------- | --------------------------------------------------------------- |
| Retrieve SAST scan results |   GET  | /sast-results         | Get detailed results from the SAST scanner for a specific scan. |
| Compare SAST results       |   GET  | /sast-results/compare | Compare SAST results from two different scans.                  |
