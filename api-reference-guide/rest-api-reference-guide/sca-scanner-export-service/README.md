# SCA Scanner   Export Service

## SCA Scanner - Export Service

## Overview

This API enables you to export reports of the data identified by a Checkmarx SCA scan. This includes detailed info about the open source packages in your project and the risks associated with them. This API can be used to generate the following types of reports:

* **Scan Report** -- shows an overview of the security of your project as well as specific vulnerabilities, legal risks, and outdated versions identified by the scan. Scan Reports can be generated in JSON, XML, PDF or CSV format.
* **Software Bill of Materials (SBOM)** - SBOMs can be generated in either CycloneDX v1.7 or SPDX v2.2 format. SPDX SBOMs are output in JSON format. For CycloneDX, there is an option to output the data as JSON or XML.
*   **Remediated Manifest File** - A replacement manifest file that contains the recommended versions for each of your packages. You can download the remediated manifest file and use it to update your project.

    _Limitations_:

    * Currently supported for the following manifest files:
      * npm `package.json`
      * Python `requirement.txt`
      * NuGet `*.csproj` and `packages.config`
    * This remediation method is relevant only for direct dependencies.

> Each API call generates a report in a single format. If you would like to generate reports in multiple formats, then you need to send a separate API call for each report.

### What's in a scan report?

The report shows an overview of the security of your project as well as specific vulnerabilities, legal risks, and outdated versions identified by the scan. Reports can be generated in pdf, xml, json, or csv format.

Reports show data divided into the following sections:

* **Packages** - shows info about the open source packages used by your project that contain risks, including: security vulnerabilities, license violations, and outdated versions. The info is separated into a direct packages table and a transitive packages table.
* **Vulnerabilities** - shows info about all of the security vulnerabilities that were identified in the open source packages used by your project, including: severity level, CVE references, remediation recommendations etc. Results are shown also for Supply Chain risks (i.e., suspected malicious packages).
* **Licenses** - shows the licenses that you have for the packages in your project and the legal risks associated with those packages.
* **Policy Violations** - shows any security Policies which the Project violates.

When you generate a report, by default all sections are included in the report. You can specify any sections that you would like to exclude from the report.

### What's in an SBOM?

Software Bill of Materials (SBOM), in simple words, is a list of all ingredients (i.e., components) of a software product. Just like you would check the ingredients of a food product before eating it, so too you should know what’s in your software before using it. Checkmarx SCA leverages our existing infrastructure for identifying vulnerabilities as well as license and supply chain risks to supplement the standard SBOM info. This creates an SBOM that provides real insight into the risks associated with your 3rd party components. This API enables creation of SBOMs in two popular formats:

* **CycloneDX** - CycloneDX is a lightweight SBOM standard for application security contexts and supply chain component analysis, used primarily for OWASP compliance.
* **SPDX** - SPDX is formed with the intent of creating a common data exchange format for information related to software packages for sharing and collection among developers.

### Workflow

1. Create a project and run a scan. Take note of the `scanId`.
2. Use `POST /requests`, specifying the `scanId`, and `fileFormat` to generate a report. Take note of the `exportId`.
3. Use `GET /requests`, specifying the `exportId` as a query parameter, to check the status of the report.
4. Once the report generation is completed, use `GET /requests/{exportId}/download`, specifying the `exportId` from the response to `POST /requests`, to download the report file.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
