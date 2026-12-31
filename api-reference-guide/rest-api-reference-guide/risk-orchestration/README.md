# Risk Orchestration

The **Risk Orchestration API** provides a unified view of security findings for a project across all supported scanning engines. Instead of querying individual scanners, you can retrieve a consolidated view of risks, aggregate risk data, and access AI-generated triage and remediation insights through a consistent REST interface.

### Example Workflow

1. Use **`GET /api/risks/aggregate`** to review aggregated risk counts and identify areas of highest exposure.
2. Use **`GET /api/risks`** to retrieve the corresponding risks using filters such as severity, scanner engine, or state.
3. Use the relevant AI Triage or AI Remediation API to submit a request or retrieve detailed AI results for the selected risk.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
