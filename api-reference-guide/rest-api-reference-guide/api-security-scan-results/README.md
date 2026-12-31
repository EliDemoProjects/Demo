# API Security Scan Results

These APIs are used to retrieve data about APIs used in your project and the associated risks that were identified by the API Security scanner.

<details>

<summary>About Checkmarx One API Security</summary>

Checkmarx **API Security Scanner** identifies the complete API inventory, exposes Shadow APIs and Zombie APIs, and identifies vulnerabilities and risks related to them with one single application. This eliminates the need for multiple API-specific tools and reduces the overhead on AppSec teams.

The scanner analyzes data from two different data sources: the actual source code and the API documentation (e.g. Swagger files), in order to get the full picture of what APIs exist and how they are being used. API Security capabilities include the following:

* **Automatic API discovery**: Identifies API endpoints without requiring manual API definition or registration by AppSec teams or developers.
* **Complete API inventory**: Discovers newly created or updated APIs as the source code is checked in or compiled by developers as early as possible in the software development cycle.
* **Unknown API identification**: Compares the full API inventory of an application with its API documentation to identify unknown, Shadow, and Zombie APIs.
* **Prioritized remediation**: Helps developers and AppSec teams to solve the most critical issues by prioritizing API vulnerabilities based on their real impact and risks.
* **Whole application coverage**: Provides a single Checkmarx One solution for the entire application, which may have both API- and non-API-based components, for a holistic view of security risk and prioritization for vulnerability remediation.
* **True shift-left approach**: Discovers APIs in application source code to identify and fix problems early in the software development cycle.

</details>

### Workflow

The following is an example of a standard workflow for running a scan and retreiving info about the APIs identified in the scan and their associated risks.

**To retreive API Security data:**

1. Use POST `api/scans` to create a scan (specifying to run the API Security scanner). Make a note of the scan\_id.
2. Use GET `api/apisec/static/api/risks/{scan_id}`, specifying the relevant `scan_id` to get a list of all risks identified in that scan. Make a note of the risk\_id and api\_id for the result that you would like to analyze.
3. Use GET `api/apisec/static/api/risks/risk/{risk_id}`, specifying the relevant `risk-id`, to get detailed info about the specific risk.
4. Use GET `api/apisec/static/api/parameter`, specifying the query parameter `api-id`, to get a list of all parameters used in the API (including info about sensitive data).

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

## API Security Endpoints Summary

| API                                    | Method | Endpoint                                    | Description                                                                                                                                                    |
| -------------------------------------- | ------ | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scan**                               |        |                                             |                                                                                                                                                                |
| Retrieve risk summary by origin        | GET    | /api/scan/{scan\_id}/risks-origin           | Get a summary of the number of API Security risks identified in each of the data sources.                                                                      |
| Retrieve overview of risks             | GET    | /api/scan/{scan\_id}/risks-overview         | Get an overview of the number of APIs identified by a particular scan, and the number of associated risks.                                                     |
| Retrieve top 10 risks                  | GET    | /api/scan/{scan\_id}/risks-types            | Get info about the top 10 API Security risk types identified in a particular scan.                                                                             |
| Retrieve number of sensitive data APIs | GET    | /api/scan/{scan\_id}/sensitive-data         | Get the number of APIs that include sensitive data (e.g., passwords, private info etc.) that were identified in a particular scan.                             |
| Retrieve number of undocumented APIs   | GET    | /api/scan/{scan\_id}/undocumented-apis      | Get the number of APIs identified in your source code that aren't in your documentation, for a particular scan.                                                |
| Get all api scan Metadata              | GET    | /api/scan/metadata                          | Get all api scan Metadata.                                                                                                                                     |
| **Risks**                              |        |                                             |                                                                                                                                                                |
| Retrieve Risk details                  | GET    | /api/risks/risk/{risk\_id}                  | Retrieve Risk details.                                                                                                                                         |
| Retrieve API Security risks            | GET    | /api/risks/{scan\_id}                       | Get detailed info about each API Security risk instance that was identified in a particular scan.                                                              |
| Retrieve grouped risk summary          | GET    | /api/risks/{scan\_id}/group/{group\_column} | Get a summary of the number of API Security risks of each value for the specified catgory (e.g., for severity, returns number of critical, high, medium, low). |
| **Parameter**                          |        |                                             |                                                                                                                                                                |
| Retrieve API parameters                | GET    | /api/parameter/                             | Retrieve API parameters.                                                                                                                                       |
