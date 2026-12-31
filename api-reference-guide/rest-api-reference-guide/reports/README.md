# Reports

This API enables users to generate Reports with info about the applications, projects and scans in their account. The API can be used to generate the following types of reports:

* **Application List Report** - gives a list of applications in your account, with detailed info about each application.
* **Project List Report** - gives a list of projects in your account, with detailed info about each project.
* **Scan List Report** - gives a list of scans run on a particular project, with detailed info about each scan.
* **Project Report** - gives detailed info about a particular project, including aggregated statistics about the vulnerabilities detected in the project broken down by state, severity, technology etc.
* **Scan Report (NEW)** - gives detailed info about a particular scan of a project in your account, including info about the vulnerabilities detected by each of the scanners. This report is more comprehensive than the standard scan report and the PDF output has an improved look and feel. Learn more about the new report format [here](https://checkmarx.com/resource/documents/en/34965-182434-checkmarx-one-reporting.html).
* **Legacy Scan Report** - gives detailed info about a particular scan of a project in your account, including info about the vulnerabilities detected by each of the scanners.

Reports can be generated in various formats (PDF, CSV, JSON) depending on the type of report being generated. Reports can be sent via email or downloaded using the download API.

> All timestamps returned in Checkmarx One reports are standardized to UTC-0, regardless of the user’s geographic location.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

## Endpoints Summary

| API                    | Method | Endpoint                         | Description                                                                                                                                      |
| ---------------------- | ------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Create a report        | POST   | /api/reports                     | Generate a new report.                                                                                                                           |
| Retrieve report status | GET    | /api/reports/{reportId}          | Check the status of a report.                                                                                                                    |
| Download a report      | GET    | /api/reports/{reportId}/download | Download a report that has been generated. The API redirects to the download URL and automatically initiates the download to your local machine. |

## Standard Workflow

**To generate a report and download it:**

* Use `POST /api/reports` to generate a report, and record the Report ID that is returned.
* Use `GET /api/{reportId}`, specifying the Report ID of the desired report, to monitor the status of the report.
* Once the report is completed, use `GET /{reportId}/download`, specifying the Report ID of the desired report, to download the report.
