# Query Editor

The Query Editor Service REST APIs provide programmatic access to creating, managing, and executing custom queries against your project’s source code. Through its endpoints, you can start query editor Audit Sessions, define queries in a structured way, and run them to detect security vulnerabilities or coding issues.

By extending beyond predefined rules, the Query Editor Service REST APIs allow teams to author custom queries that reflect their own coding practices, frameworks, and security requirements. Queries can be validated in real time, refined to reduce noise, and shared across projects for consistent policy enforcement. Whether you are fine-tuning existing rules or building a tailored library of security checks, the API helps ensure that code is scanned with precision and aligned to organizational standards.

In addition, Checkmarx provides a set of query builder APIs. These APIs enable you to leverage GPT AI to assist you in constructing your queries.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

### Workflow

> The Query Editor APIs are primarily asynchronous, meaning results are not returned immediately in the response. Instead, each API call provides a requestId, which must be used with a separate status-check API to retrieve the outcome. Because of this, working with these APIs can be more complex. We recommend following the workflow outlined below.

#### Initiate an Audit Session

All queries are created and edited in the context of an active **Audit Session**. In order to begin submitting customized queries, you must first create a session. Here is a step-by-step walkthrough of how to initiate a session, using a **projectID** and a **scanID** from a Checkmarx One project:

1. Submit the **Project Session** request body in `POST /api/query-editor/sessions` to initiate a `Detect Language` request. A **sessionId** is generated. Usually, language detection takes some time; therefor, a **requestId** is returned for use in tracking request progress. In rare cases, the API immediately returns detected language, so no requestId is provided — you can skip to step 3.
2. Submit the **sessionId** and **requestId** using `GET /api/query-editor/sessions/{sessionId}/requests/{requestId}` to verify that the `Detect Language` request was successfully completed
3. Use `POST /api/query-editor/sessions/{sessionId}/sources/scan`, to initiate a scan of the Audit Session's source code. A **requestId** is returned.
4. Submit the **requestId**, retrieved in the previous step, using `GET /api/query-editor/sessions/{sessionId}/requests/{requestId}`, to verify that the scan has succesfully completed.

Audit Session is now active.

#### Create a Query

Now that your Audit Session is active, you can create queries in the session.

1. Submit the **sessionId**, along with the **Create Query Request** body, using `POST /api/query-editor/sessions/{sessionId}/queries`. A **requestId** is returned.
2. Submit the **requestId**, using `GET /api/query-editor/sessions/{sessionId}/requests/{requestId}` to verify the success of the query creation. A unique ID is returned for this query (often referred to as editorQueryId). Save this ID for use in other Query APIs, e.g. `Execute the queries on the Audit Session scanned project` API. Your Audit Session is now configured with queries.

#### Execute a Query

To run the queries on your Audit Session's scanned project, do as follows:

1.  Submit the unique query Id (retrieved in step 2 of the Create a Query section), or an array of unique query Ids, along with query source/s, using `POST /api/query-editor/sessions/{sessionId}/queries/run`. A **requestId** is returned.

    > If you need to retrieve this ID, submit your **sessionID** using `GET /api/query-editor/sessions/{sessionId}/queries`. This API returns a list of all queries associated with that Audit Session, along with their corresponding IDs.
2. Submit the **requestId** using `GET /api/query-editor/sessions/{sessionId}/requests/{requestId}` to verify the success of the query execution. Significant query data is returned. One of the returned items is called **resultsId**. Save this ID for use in viewing results.

#### View Results

Now that you have run a query, you can view the vulnerabilities identified by the executed query.

1. Submit the **resultsId** (retrieved in step 2 of the Execute a Query section) using `GET /api/query-editor/sessions/{sessionId}/results/{resultsId}/vulnerabilities`. This returns data of vulnerabilities identified by the executed query, including their unique **vulnerabilyId**.
2. To view the nodes of a specific vulnerability, submit the **vulnerabilityId** using the `Retrieve specific vulnerability data` API.
3. To access debug messages that can help you with remediation of the identified vulnerabilities, submit the **resultsId** using `GET /api/query-editor/sessions/{sessionId}/results/{resultId}/debug-messages`

## Query Editor API Endpoints Summary

| API                                                      | Method | Endpoint                                                                     | Description                                                                              |
| -------------------------------------------------------- | ------ | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **Sessions**                                             |        |                                                                              |                                                                                          |
| Create new Audit Session                                 | POST   | `/sessions`                                                                  | Use this API to create a new Audit Session.                                              |
| Refresh Audit Session                                    | PATCH  | `/sessions/{sessionId}`                                                      | Use this API to reactivate an Audit Session before it times out.                         |
| Delete Audit Session                                     | DELETE | `/sessions/{sessionId}`                                                      | Use this API to delete a specific Audit Session                                          |
| Retrieve Audit Session logs                              | GET    | `/sessions/{sessionId}/logs`                                                 | Get all logs for a specific Audit Session                                                |
| **Sources**                                              |        |                                                                              |                                                                                          |
| Scan Audit Session sources                               | POST   | `/sessions/{sessionId}/sources/scan`                                         | Scan the source code submitted in a previously created Audit Session.                    |
| **Queries**                                              |        |                                                                              |                                                                                          |
| Create/Override query                                    | POST   | `/sessions/{sessionId}/queries`                                              | Use this API to create a new query or override details of a preexisting query.           |
| Retrieve all queries                                     | GET    | `/sessions/{sessionId}/queries`                                              | Retrieve a list of queries in a specific Audit Session.                                  |
| Retrieve data for a specific query                       | GET    | `/sessions/{sessionId}/queries/{editorQueryId}`                              | Retrieve data for a specific query in a specific Audit Session                           |
| Delete a specific custom/overridden query                | DELETE | `/sessions/{sessionId}/queries/{editorQueryId}`                              | Submit a unique query ID to delete that query.                                           |
| Update specific query metadata                           | PUT    | `/sessions/{sessionId}/queries/{editorQueryId}`                              | Update the metadata of one query, identified by its unique query ID                      |
| Update multiple query sources                            | PUT    | `/sessions/{sessionId}/queries/sources`                                      | Update an array of unique query IDs with their updated query sources                     |
| Validate the queries provided                            | POST   | `/sessions/{sessionId}/queries/validate`                                     | Validate a potential query source before applying any updates.                           |
| Execute the queries on the Audit Session scanned project | POST   | `/sessions/{sessionId}/queries/run`                                          | Run the queries in your Audit Session                                                    |
| **Requests**                                             |        |                                                                              |                                                                                          |
| Retrieve status of a specific request                    | GET    | `/sessions/{sessionId}/requests/{requestId}`                                 | Retrieve the status of a request you have passed in other Query Editor APIs              |
| Cancel a specific request execution                      | DELETE | `/sessions/{sessionId}/requests/{requestId}`                                 | Use this API to abort a specific request before it has completed                         |
| **Results**                                              |        |                                                                              |                                                                                          |
| Retrieve summary for all session runs                    | GET    | `/sessions/{sessionId}/results`                                              | Retrieve a list of all the results for the given session.                                |
| Retrieve all vulnerabilities for a result                | GET    | `/sessions/{sessionId}/results/{resultId}/vulnerabilities`                   | Use this API to view all of the vulnerabilities found by a specific query                |
| Retrieve specific vulnerability data                     | GET    | `/sessions/{sessionId}/results/{resultId}/vulnerabilities/{vulnerabilityId}` | Retrieve a specific vulnerability that was identified by a query execution.              |
| Retrieve specific result debug messages                  | GET    | `/sessions/{sessionId}/results/{resultId}/debug-messages`                    | Retrieve debug messages to assist in analyzing and remediating detected vulnerabilities. |
| **Assistant**                                            |        |                                                                              |                                                                                          |
| Retrieve Query Builder history                           | GET    | `/sessions/{sessionId}/gpt`                                                  | Get GPT history for the given SessionId.                                                 |
| Delete Query Builder (GPT) history                       | DELETE | `/sessions/{sessionId}/gpt`                                                  | Delete Query Builder (GPT) history for the given SessionId.                              |
| Process Query Builder (GPT) request.                     | POST   | `/sessions/{sessionId}/gpt`                                                  | Process a Query Builder (GPT) prompt request for the given SessionId.                    |
