# Using SCA APIs

Several of the SCA external (REST) APIs are available for use by Checkmarx One users. Checkmarx One users access these endpoints by replacing the SCA base URL with `<Checkmarx_One_Base_URL>/api/sca`. The following are the APIs that are available and the links to their documentation.

* [Export Service (Reports)](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/uysh5pr66isjr-sca-scanner-export-service-rest-api) - This API is used for generating SBOMs and SCA Scan Reports.
* [Management of Risk and Packages](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/e0e32e7a8c0e6-sca-scanner-management-of-risk-rest-api) - These APIs are used for triaging risk by changing the state of risks and adding comments. You can also mark packages as 'Muted' or 'Snoozed' so that associated risks won't be considered.
* [Management of Package Licenses](https://checkmarx.com/resource/documents/en/34965-228324-sca-management-of-package-licenses.html) - If you are aware of a license that is relevant for a particular package that was not identified by Checkmarx, you can use this API to add the license manually to the package.
* [File Analysis](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/5rdrm15x0nf6p-checkmarx-sca-file-analysis-service-rest-api) - These APIs enable you to upload a supported type of report file for SCA analysis, and retrieve results.

[Running scans](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/i3mwd8u3zyoox-run-a-scan) and [Scan Recalculation](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/ujgdb6y91vtae-run-scan-recalculation) for the SCA scanner are done using the relevant Checkmarx One APIs.<br>

Authentication is done using the standard Checkmarx One [JWT access token](/broken/pages/1c3b4348c6b39a0c5431c616ee15d97931b257bf).
