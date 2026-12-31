# AI Remediation

The **AI Remediation REST API** enables you to submit vulnerabilities for AI-powered remediation and retrieve the resulting remediation details, including a patch and a ready-to-use prompt for a coding agent.

You can submit vulnerabilities from one or more scans of a project in a single request.

Remediation requests are processed asynchronously. After submitting a request, retrieve the remediation results using the remediation details endpoints. If remediation is still in progress, the API returns the current job status for each result until the completed remediation details are available.

### Limitations

* Currently supported for `SCA` and `SAST` vulnerabilities only.
* A single request is limited in the number of scans, results, and findings it can include. Requests above the limits are rejected with `400`.

## Example Workflow

1. Use **`GET /api/results`** to retrieve the `alternateId` for each vulnerability you want to remediate.
2. Use **`POST /v2/remediate`** to submit the vulnerabilities for AI-powered remediation.
3. Use **`GET /remediation-details/{scan_id}/{result_id}`** (or **`GET /remediation-details/{scan_id}`** for several results of the same scan) to retrieve the remediation results.
4. If a result is still in progress, repeat the GET request until the completed remediation details are returned.
5. Optionally, use the `remediationID` of a completed result with **`GET /remediation/{remediation_id}/export`** to retrieve the patch and a coding-agent prompt.

## Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

## Permissions

To execute calls against the AI Remediation API, the user or OAuth client associated with the access token must have the appropriate Access Management (AM) permissions assigned in Checkmarx One:

* **Initiate AI Remediation (`POST /v2/remediate`):** Requires the `update-risk-management` permission.
* **Retrieve remediation details and exports (`GET /remediation-details/...`, `GET /remediation/{remediation_id}/export`):** Requires the `view-risk-management` permission.

> **Note:**
>
> * **Credits:** Initiating AI Remediation consumes Checkmarx Assist / AI consumption credits. The request returns `402` if the tenant does not have enough credits for the new work.
> * **Pull requests:** Generating automated pull requests requires a valid SCM integration token with write permissions to the target repository.
> * **Predefined roles:** The `ast-admin` role includes the AI remediation permissions. For custom service accounts and pipeline integrations, assign the permissions listed above.

## AI Remediation Endpoints Summary

| API                                                | Method | Endpoint                                     | Required Permission      | Description                                                                                         |
| -------------------------------------------------- | ------ | -------------------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------- |
| Initiate AI Remediation                            | POST   | /v2/remediate                                | `update-risk-management` | Submits an asynchronous request to remediate vulnerabilities across one or more scans of a project. |
| Retrieve AI Remediation Details                    | GET    | /remediation-details/{scan\_id}/{result\_id} | `view-risk-management`   | Retrieves the remediation details for one vulnerability.                                            |
| Retrieve AI Remediation Details (Multiple Results) | GET    | /remediation-details/{scan\_id}              | `view-risk-management`   | Retrieves the remediation details for several vulnerabilities of one scan.                          |
| Export AI Remediation                              | GET    | /remediation/{remediation\_id}/export        | `view-risk-management`   | Retrieves the patch and a coding-agent prompt for a completed remediation.                          |
