# IaC Security Results

Get results for each of the infrastructure vulnerabilities detected in a specific IaC Security scan (by scan ID). This API returns full details about each vulnerability detected, including the type of vulnerability, platform , severity etc. You can limit the results, by using pagination and/or setting filter parameters.

> In the API code, the IaC Security scanner is often referred to as [KICS](https://docs.kics.io/latest/), which is the name the Checkmarx open source scanner used to detect IaC vulnerabilities.

> If you would like to get the IaC Security results together with results from the other scanners run on the scan, use `GET /api/results`.

### Workflow

1. Use `POST /api/scans` to create a scan (specifying to run the IaC Security scanner), generating a `scan-id`.
2. Use the `scan-id` with `GET /api/kics-results` to get the results of that IaC Security scan.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
