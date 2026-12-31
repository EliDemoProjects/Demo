# AI Triage

The **AI Triage REST API** enables you to submit vulnerabilities for AI-powered triage and retrieve the resulting analysis.

You can triage vulnerabilities from one or more scans of a project in a single request, by specifying the scan, the scanner type, and the result IDs.

Triage requests are processed asynchronously. After submitting a request, use the corresponding GET endpoint to retrieve the triage result. If processing is still in progress, the API returns the current job status until the result is available.

### Limitations

* Currently supported for `SCA` and `SAST` vulnerabilities only.

## Example Workflow

1. Use **`GET /api/results`** to retrieve the `alternateId` values for the vulnerabilities you want to triage.
2. Use **`POST /v2/triage`** to submit one or more vulnerabilities for AI-powered triage.
3. Use **`GET /api/risks`** to retrieve the `groupId` for the corresponding vulnerability group within the project.
4. Use **`GET /v2/triage/{project_id}/{group_id}`** to retrieve the AI triage result.
5. If the response indicates that processing is still in progress, repeat the GET request until the completed analysis is returned.

## Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

## Permissions

To execute calls against the AI Triage API, the user or OAuth client associated with the access token must have the appropriate Access Management (AM) permissions assigned in Checkmarx One:

* **Initiate AI Triage (`POST /v2/triage`):** Requires the `update-result` permission.
* **Retrieve AI Triage Results (`GET /v2/triage/{project_id}/{group_id}`):** Requires the `view-results` permission.

> **Note:**
>
> * **Credits:** Initiating AI Triage consumes Checkmarx Assist / AI consumption credits. The request returns `402 Insufficient AI consumption credits` if the tenant has exhausted its allocated credits.
> * **Predefined Roles:** The `ast-admin` role includes all AI triage permissions. Users with read-only roles (such as `ast-viewer`) can retrieve completed triage results if granted `view-results`, but cannot trigger new triage requests.

## AI Triage Endpoints Summary

| API                        | Method | Endpoint                             | Required Permission | Description                                                                                       |
| -------------------------- | ------ | ------------------------------------ | ------------------- | ------------------------------------------------------------------------------------------------- |
| Initiate AI Triage         | POST   | /v2/triage                           | `update-result`     | Submits an asynchronous request to triage vulnerabilities across one or more scans of a project.  |
| Retrieve AI Triage Results | GET    | /v2/triage/{project\_id}/{group\_id} | `view-results`      | Retrieves the AI triage result, confidence score, and analysis details for a vulnerability group. |
