# SAST Results Predicates

### Recurrent Vulnerabilities

Checkmarx One tracks vulnerabilities throughout your SDLC by assigning a `similarityId` to each vulnerability instance in your scan. This enables Checkmarx One to track that particular instance in future scans. This means that after the initial scan of a project, if the **identical** vulnerability is detected in subsequent scans it is automatically marked as a **Recurrent** vulnerability.

> A **Recurrent** vulnerability is defined as a vulnerability with the identical Source Node and Sink Node as well as the identical Attack Vector elements. If even minor changes were introduced to any of these elements (even though the nature of the threat is the same), the `similarityId` will be different, causing the vulnerability to be identified as a **New** vulnerability.

### Concept: Predicates

Each vulnerability has a **Predicate** associated with it, which is comprised of the following attributes, **state**, **severity** and **comments**. After reviewing the results of a scan, you have the ability to triage the results by changing these attributes, creating a new predicate. If a subsequent scan discovers a vulnerability with the identical `similarityId`, its **status** will be marked as **Recurrent**, and the **state**, **severity** and **comments** from the previous scan will be applied to the new scan. Each time that you modify the **state**, **severity** or **comments** associated with a vulnerability’s `similarityId`, a new predicate is created, with an associated unique `predicate id`. For more information about triaging results, see [Managing (Triaging) Vulnerabilities](https://checkmarx.com/resource/documents/en/34965-68516-managing--triaging--vulnerabilities.html).

### Endpoint Summary

The following is a list of Checkmarx One APIs that relate to SAST Results Predicates:

| API                                       | Method | Endpoint                                                             | Description                                                                                               |
| ----------------------------------------- | ------ | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Change a SAST predicate                   | POST   | api/sast-results-predicates                                          | Creates a new predicate for all instances of a particular vulnerability similarity group                  |
| Change a SAST predicate for attack vector | POST   | api/sast-results-predicates/attack-vector                            | Creates a new predicate for all instances of a particular attack vector                                   |
| Update a SAST predicate                   | PATCH  | api/sast-results-predicates                                          | Update the comment for a SAST predicate                                                                   |
| Retrieve bulk predicates                  | GET    | api/sast-results-predicates/changelog                                | Retrieve a changelog of all attribute changes made to a specific vulnerability instance, project, or scan |
| Retrieve SAST predicates                  | GET    | api/sast-results-predicates/{similarityId}                           | Retrieve the predicates for a specific vulnerability instance                                             |
| Retrieve latest SAST predicate            | GET    | api/sast-results-predicates/{similarityId}/latest                    | Retrieve the details of the latest predicate that was created for a particular vulnerability instance     |
| Recalculate summary counters              | POST   | api/sast-results-predicates/recalculateSummaryCounters               | Fix the results summary of a scan to reflect the actual number of results                                 |
| Retrieve predicates by attack vector      | GET    | api/sast-results-predicates                                          | Retrieve the the predicates for a specific attack vector                                                  |
| Delete a SAST predicate                   | DELETE | api/sast-results-predicates/{similarityId}/{projectID}/{predicateID} | Delete a specific predicate                                                                               |
