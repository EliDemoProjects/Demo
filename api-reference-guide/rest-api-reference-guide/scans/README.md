# Scans

Checkmarx One scans identify vulnerabilities in your source code. You can specify which scanners to run for each scan (**SAST, SCA, IaC Security, Containers, API Security, Secret Detections**, **Scorecard**, **AI Supply Chain Security** and **Fusion**). Each scan is run on a Checkmarx One Project (a logical entity representing a source code repository).

The `/api/scans` endpoints enable you to run scans, get info about scans that have run in your account and check their status. You can also cancel and delete scans.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

### Workflow

The following are examples of standard workflows for using the scans APIs together with other Checkmarx One APIs to run scans and retrieve scan results.

> You must first create a project in your account either using the Checkmarx One web portal or using the `POST /api/projects` API before you can run the scan.

**To scan source code from a zip archive:**

1. Use `POST /api/projects` to generate a Project ID.
2. Use `POST /api/uploads` to generate an upload link.
3. Use `PUT {uploadLink}` , specifying the path to your zip archive, to upload your file.
4. Use `POST /api/scans`, specifying the Project ID and upload link, to scan the zip file.
5. Use `GET /api/scans/{scanId}` to check the status of the scan.
6. View the results using `GET /api/results`, specifying the Scan ID.

Alternatively, you can view the results in the Checkmarx One web application (UI), see [Scan Results](https://docs.checkmarx.com/en/34965-253659-viewing-scan-results-in-the-results-viewers.html#UUID-0d627e4d-5a3b-0c5b-e84f-af9cc20bc3b1).

**To scan from a Git repo:**

1. Use `POST /api/projects` to generate a Project ID.
2. Use `POST /api/scans`, specifying the Git repo URL and Project ID to scan the Project.
3. Use `GET /api/scans/{scanId}` to check the status of the scan.
4. View the results using `GET /api/results`, specifying the Scan ID. Alternatively, you can view the results in the Checkmarx One web application (UI), see [Scan Results](https://docs.checkmarx.com/en/34965-253659-viewing-scan-results-in-the-results-viewers.html#UUID-0d627e4d-5a3b-0c5b-e84f-af9cc20bc3b1).

#### Scanning from an SBOM (for SCA)

You can run an SCA scan on the content of an uploaded SBOM file, see [documentation](https://docs.checkmarx.com/en/34965-322318-sca-scanner.html#UUID-2865b187-60e6-84f0-67c8-c5313ef205fc_section-idm33485091443786). In order to scan from an SBOM, you need to specify the `sca` scanner as the config type, and you need to submit the config value `"sbom": "true"`. Also, in the handler section you need to submit `"uploadFormat": "single"`.

<details>

<summary>Sample SBOM scan request body</summary>

```json
{
"type": "upload",
"handler": {
  "uploadUrl": "https://ast-master-components.dev.cxast.net/storage/uploads.master-cmp.eu-west-1-941355383184/740aa470-35c9-4d90-8122-fd1e220e5935/8d371d7e-63e1-4b01-ad64-374a0797ff96?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIA5WLJHHGIGT6ZGUEL%2F20250808%2Feu-west-1%2Fs3%2Faws4_request&X-Amz-Date=20250808T084937Z&X-Amz-Expires=86400&X-Amz-Signature=c3b0691e9748792357479428318451ba06dd16fade330bb1e7a18b6c264fd2a3&X-Amz-SignedHeaders=host",
  "branch": "",
  "uploadFormat": "single",
  "uploadName": "repostore-sbom (1).json"
},
"project": {
  "id": "e9d6d949-bd05-4c48-b75e-2b0842f69eec",
  "tags": {
    "228": ""
  }
},
"config": [
  {
    "type": "sca",
    "value": {
      "enableContainersScan": "false",
      "sbom": "true"
    }
  }
],
"tags": {}
}
```

</details>

#### Workflow for API Security Scanner

The API Security Scanner identifies API security risks using two types of data sources: your project's source code and the Swagger file. In order to harness the full capabilities of the API Scanner it is recommended to submit both types of data sources. Analysis of the source code is accomplished by running the `sast` scanner together with the `apiSec` scanner. **To run a comprehensive API Security scan from zip archives:**

1. Use `POST /api/projects` to generate a Project ID.
2. Use `POST /api/uploads` to generate an upload link for the source code.
3. Use `POST /api/uploads` to generate a second upload link for the Swagger file.
4. Use `PUT /{uploadLink}` , specifying the path to your source code zip archive, to upload your source code file.
5. Use `PUT /{uploadLink}` , specifying the path to your Swagger zip archive, to upload your Swagger file.
6. Use `POST /api/scans`, specifying the following:
   1. The project ID
   2. The `handler` object that includes the property `uploadUrl` with the upload link of your source code
   3. The scanner types, specifying `sast` and `apiSec`
   4. The `apiSec` scanner object including a `value` with a property `uuid` with the upload link for the Swagger file.

<details>

<summary>Sample API Sec scan request body</summary>

```json
{
"type": "upload",
"handler": {
    "uploadurl": "https://master.cxast.com/storage/uploads.master.cxast.com-eu-west-1-94135634441234/2023_05_11_06_23_19.385?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ast%2F2064343551234%2Feu-west-1%2Fs3%2Faws4_request&X-Amz-Date=20210513454319Z&X-Amz-Expires=86400&X-Amz-Signature=b0e305be6b4cst645trw84&X-Amz-SignedHeaders=host",
    "project": {
       "id": "a26274f8-6a08-4344-9a43-185cb99cdef5",
       "tags": {}
    },
    "config": [
      {
       "type": "sast",
       "value": {
          "incremental": "false"
       }
     },
     {
       "type": "apisec",
       "value": {
          "uuid": "caeec12e-eaab-453e-a3de-807e0a5492e5"
      }
    },
     {
       "type": "containers",
       "value": {}
    }
  ],
  "tags": {}
 }
}
```

</details>

## Scans Endpoints Summary

| API                                           | Method | Endpoint                     | Description                                                                                                                                                                           |
| --------------------------------------------- | ------ | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scans**                                     |        |                              |                                                                                                                                                                                       |
| Run a scan                                    | POST   | /scans                       | Run a scan from a zip archive, Git repo or Confluence space.                                                                                                                          |
| Retrieve list of scans                        | GET    | /scans                       | Get a list of scans, with detailed information about each scan.                                                                                                                       |
| Retrieve scan details                         | GET    | /scans/{id}                  | Get details about a specific scan, including the current status of the scan.                                                                                                          |
| Cancel a scan                                 | PATCH  | /scans/{id}                  | Cancel a scan.                                                                                                                                                                        |
| Delete a scan                                 | DELETE | /scans/{id}                  | Delete a scan.                                                                                                                                                                        |
| Retrieve scan workflow                        | GET    | /scans/{id}/workflow         | Get a detailed workflow, listing the tasks performed for a specific scan.                                                                                                             |
| Retrieve list of scans with unlimited filters | POST   | /scans/byfilters             | Get a list of scans with detailed information about each scan, similar to GET /scans. However, this API does not have a limit for the number of characters used in filter submission. |
| Retreive scan status summary                  | GET    | /scans/summary               | Get a summary of the status of the scans in your account.                                                                                                                             |
| Retrieve templates                            | GET    | /scans/templates             | Get the list of the available config-as-code template files that are under the dedicated directory.                                                                                   |
| Retrieve template file                        | GET    | /scans/templates/{file-name} | Get a config-as-code template file.                                                                                                                                                   |
| Retrieve tags                                 | GET    | /scans/tags                  | Get a list of all scan tags used in your account.                                                                                                                                     |
| Update scan tags                              | PUT    | /scans/{id}/tags             | Update tags applied to a scan.                                                                                                                                                        |
| Retrieve values for fields                    | GET    | /scans/fieldValues           | Get a list of all values in your tenant account for specific fields (e.g., project name, scan ID etc.).                                                                               |
| **Scan Recalculation**                        |        |                              |                                                                                                                                                                                       |
| Run scan recalculation                        | POST   | /scans/recalculate           | Run a recalculation of the results from the previous scan of the specified project branch.                                                                                            |
| Flag a scan as needing recalculation          | PUT    | /scans/need-recalculation    | Flag a project branch for which changes have been made that require a recalculation of the scan results.                                                                              |
