# IaC Security Results Predicates

### Recurrent Vulnerabilities

Checkmarx One tracks vulnerabilities throughout your SDLC by assigning a `similarityId` to each vulnerability instance in your scan. This enables Checkmarx One to track that particular instance in future scans. This means that after the initial scan of a project, if the **identical** vulnerability is detected in subsequent scans it is automatically marked as a **Recurrent** vulnerability.

> A **Recurrent** vulnerability is defined as a vulnerability with the identical Source Node and Sink Node as well as the identical Attack Vector elements. If even minor changes were introduced to any of these elements (even though the nature of the threat is the same), the `similarityId` will be different, causing the vulnerability to be identified as a **New** vulnerability. Each vulnerability has a “Predicate” associated with it, which is comprised of the following attributes, **state**, **severity** and **comments**. After reviewing the results of a scan, you have the ability to triage the results by changing these predicates. If a subsequent scan discovers a vulnerability with the identical `similarityId`, its **status** will be marked as **Recurrent**, and the **state**, **severity** and **comments** from the previous scan will be applied to the new scan. Each time that you modify the **state**, **severity** or **comments** associated with a vulnerability’s `similarityId`, a new predicate is created, with an associated unique predicate id. For more information about triaging results, see [Managing (Triaging) Vulnerabilities](https://checkmarx.com/resource/documents/en/34965-68516-managing--triaging--vulnerabilities.html).

## Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

### Endpoint Summary

The following is a list of Checkmarx One APIs that relate to Results Predicates:

| API                  | Method | Endpoint                                  | Description                                   |
| -------------------- | ------ | ----------------------------------------- | --------------------------------------------- |
| Create a predicate   | POST   | `/kics-results-predicates`                | Creates a new predicate                       |
| Retrieve a predicate | GET    | `/kics-results-predicates/{similarityId}` | Retrieves the details of a specific predicate |
