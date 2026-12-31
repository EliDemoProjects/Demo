# Reports   Customized

This API enables users to generate various types of reports based on the data in their Checkmarx One account. These reports are more comprehensive than the standard reports generated using `/reports` (v1) APIs, and the PDF output has an improved look and feel. Learn more about the new report format [here](https://checkmarx.com/resource/documents/en/34965-182434-checkmarx-one-reporting.html).

This API also enables report customization by specifying the sections to include and applying filters to the data. You can retrieve the reports via API or by specifying email recipients. The success response returns a `reportId` which can be used to download the report using `GET reports/{reportId}/download`.

The following reports can be generated with this API:

* **Improved Project Report** - gives detailed info about one or more projects, including aggregated statistics about the vulnerabilities detected in the project broken down by state, severity, technology etc.
* **Improved Scan Report** - Gives detailed information about a particular scan of a project in your account, including information about the vulnerabilities detected by each scanner. This report is more comprehensive than the standard scan report, and the PDF output has an improved look and feel. For Container Security results, the CSV format includes the Package Id, Package Version, and Fixed Version columns. If no fixed version is available, the Fixed Version value is -. Learn more about the new report format [here](https://checkmarx.com/resource/documents/en/34965-182434-checkmarx-one-reporting.html).
* **AI-BOM Scan Report** - generates a CycloneDX-compliant (**CycloneDX v1.7**) bill of materials that represents the project as the root component, with all AI assets discovered in that scan - such as LLMs, AI SDKs and APIs, AI frameworks, AI agents, and MCP servers and clients - modeled as components connected through dependency relationships.
* **Application SBOM Report** - generates an SBOM report for a Checkmarx One application. The report can be filtered to include data identified by the SCA and/or Container Security scanners in all projects associated with that application. Data is taken from the last successful scan of the project. The report can be generated in **CycloneDX v1.7** or **SPDX v2.3** formats.

> All timestamps returned in Checkmarx One reports are standardized to UTC-0, regardless of the user’s geographic location.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
