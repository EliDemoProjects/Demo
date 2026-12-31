# Cloud Insights

Checkmarx One Cloud Insights offers actionable insights about which risks identified in your system are associated with runtime environments. By integrating with runtime environments, developers can verify that code fixes make their way through every step of the SDLC, including the container image and clusters.

After obtaining the information from CNAPP or cloud security vendors (Wiz, AWS or other 3rd party vendors), Cloud Insights matches container image names with the Checkmarx One project name and corresponding source code repository. We then correlate runtime data with the risk calculation based on detected vulnerabilities and misconfigurations identified earlier in the SDLC.

{% hint style="info" %}
For integration with AWS or Wiz, use the procedures described [here](https://docs.checkmarx.com/en/34965-231468-cloud-insights.html). For other CNAPP vendors, use the workflow described below.
{% endhint %}

### Workflow

The following procedure explains the E2E workflow for using APIs to set up a Cloud Insights enrichment account, ingesting data from the provider and share Checkmarx One scan results with the vendor.

{% stepper %}
{% step %}
#### Create account and run enrichment

1. Create a JSON enrichment file, following the specifications described in [Creating a JSON Enrichment File](https://docs.checkmarx.com/en/34965-248280-enrichment-workflow-for-other-cnapp-vendors.html#UUID-719f2342-5999-9a64-2897-c86c4fb3b919_UUID-dadc8b6a-7ff4-e726-b358-877aa42769b4).
2. Use `POST /cnas/accounts/enrich` to create a new Cloud Insights enrichment account using the ExternalID that was provided by Checkmarx. Take note of the Account ID that is returned.
3. Use `POST /api/uploads` to generate an upload link.
4. Use `PUT /{uploadLink}` to upload the JSON enrichment file to the pre-signed URL.
5. Use `POST /api/accounts/{id}/enrich`, specifying the Account ID and upload link, to trigger the enrichment process. This returns a syncId.
6. Use `GET /accounts/{id}/logs` to submit the syncId and check on the status of the enrichment process.
{% endstep %}

{% step %}
#### Obtain results

{% hint style="info" %}
These APIs can be used to import results from Checkmarx One into the 3rd party platform.
{% endhint %}

1. Use `GET /cnas/accounts/{accountID}/resources` to obtain the Project ID of a Checkmarx One project associated with a specific image.
2. Use `GET /scans`, specifying the Project ID in the query params, in order to obtain the Scan ID of the most recent scan of that project.
3. Use `GET /results` or `GET /sast-results`, specifying the Scan ID in the query parameters, in order to obtain results for all risks identified in that scan of that project.

Alternatively, you can view the results on the Cloud Insights screen of the Checkmarx One web application (UI).
{% endstep %}
{% endstepper %}

## Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

### Permissions and license

All of the Cloud Insights APIs require a valid Cloud Insights license; without one, the call returns `403`. In addition, read operations require the permission `view-cnas` and write operations require the permission `manage-cnas`.

## Cloud Insights Endpoints Summary

| API                                              | Method | Endpoint                      | Description                                                                                                                                                               |
| ------------------------------------------------ | ------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Accounts**                                     |        |                               |                                                                                                                                                                           |
| Create a Cloud Insights enrichment account       | POST   | `/accounts/enrich`            | Create a new Cloud Insights enrichment account by submitting the `ExternalID` that you received from your Checkmarx support agent and designating a name for the account. |
| Run Cloud Insights enrichment                    | POST   | `/accounts/{id}/enrich`       | Use this API to import a JSON file that contains your Cloud Insights enrichment data for this account.                                                                    |
| Get list of Cloud Insight accounts by externalId | GET    | `/accounts/enrich`            | Get a list of Cloud Insights accounts by submitting the `ExternalId` that you received from your Checkmarx support agent.                                                 |
| Start an asynch enrichment                       | POST   | `/v2/accounts/{id}/enrich`    | Initiate the creation of a Cloud Insights account without waiting for the process to finish.                                                                              |
| Retrieve Cloud Insights account info             | GET    | `/accounts/{id}`              | Use this API to retrieve info about a specific Cloud Insights account.                                                                                                    |
| Delete Cloud Insights account                    | DELETE | `/accounts/{id}`              | Delete a specific Cloud Insights account.                                                                                                                                 |
| Retrieve account logs                            | GET    | `/accounts/{id}/logs`         | Get logs associated with a Cloud Insights enrichment account.                                                                                                             |
| Retrieve an account log by ID                    | GET    | `/accounts/{id}/logs/{logId}` | Retrieve the details of a specific log event, including the operation that was performed.                                                                                 |
| **Containers**                                   |        |                               |                                                                                                                                                                           |
| Retrieve list of containers in an account        | GET    | `/accounts/{id}/containers`   | Retrieve a list of containers in this Cloud Insights account together with the Checkmarx One project associated with each container.                                      |
| Retrieve list of resources in an account         | GET    | `/accounts/{id}/resources`    | Retrieve a list of resources in this Cloud Insights account together with the Checkmarx One project associated with each resource.                                        |
