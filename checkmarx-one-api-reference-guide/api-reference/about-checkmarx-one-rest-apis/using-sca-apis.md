# using sca apis

Several SCA external (REST) APIs are available for use by Checkmarx One users. Access these endpoints by replacing the SCA base URL with `<Checkmarx_One_Base_URL>/api/sca`.

The following APIs are available:

* [Export Service (Reports)](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/uysh5pr66isjr-sca-scanner-export-service-rest-api) — Used for generating SBOMs and SCA Scan Reports.
* [Management of Risk and Packages](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/e0e32e7a8c0e6-sca-scanner-management-of-risk-rest-api) — Used for triaging risk by changing risk states and adding comments. You can also mark packages as “Muted” or “Snoozed” so that associated risks are not considered.
* [Management of Package Licenses](https://checkmarx.com/resource/documents/en/34965-228324-sca-management-of-package-licenses.html) — If you are aware of a license relevant to a particular package that was not identified by Checkmarx, use this API to add the license manually to the package.
* [File Analysis](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/5rdrm15x0nf6p-checkmarx-sca-file-analysis-service-rest-api) — Enables you to upload a supported report file type for SCA analysis and retrieve results.

[Running scans](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/i3mwd8u3zyoox-run-a-scan) and [Scan Recalculation](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/ujgdb6y91vtae-run-scan-recalculation) for the SCA scanner are performed using the relevant Checkmarx One APIs.

Authentication uses the standard Checkmarx One [JWT access token](/broken/pages/2382be306dbddae248a13de2f91709bcb01c0794).
