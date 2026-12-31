# Scan Configuration

## Scan Configuration

## Overview

The **Checkmarx One Scan Configuration APIs** allow users to view and manage scan configuration settings at both the **tenant** and **project** levels.

Checkmarx One applies configuration settings using the following hierarchy (from highest to lowest precedence):

**Tenant → Project → Configuration as Code → Scan**

If the same configuration setting is defined at multiple levels, **the more specific level takes precedence**. However, if a setting is defined at a higher level as `"allowOverride": false`, that setting is enforced and cannot be overridden by lower levels.

> These APIs enable configuration at the **tenant** and **project** level. To override these configurations when running a specific scan, use the `config` field in the `POST Run a scan` API.

### Configuration Parameters

The following is a list of configuration parameters by category, with a brief description.

> For a broader explanation of the various configurations, follow the link to documentation by scanner: [sast](https://docs.checkmarx.com/en/34965-338660-sast-configuration-options.html), [sca](https://docs.checkmarx.com/en/34965-349223-sca-configuration-options.html), [kics](https://docs.checkmarx.com/en/34965-349222-iac-security-configuration-options.html), [containers](https://docs.checkmarx.com/en/34965-357315-container-security-configuration-options.html), [secret detection](https://docs.checkmarx.com/en/34965-531300-secret-detection-configuration-options.html).

Examples of each configuration parameter are provided in the request example of `PATCH /tenant` and `PATCH /project` APIs.

<details>

<summary>SAST</summary>

| Parameter                                     | Description                                                                                                                         | Allowed Values             |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| `scan.config.sast.presetName`                 | Specifies the SAST preset containing the predefined security query set used for the scan (default: ASA Premium).                    |                            |
| `scan.config.sast.defaultConfigId`            |                                                                                                                                     |                            |
| `scan.config.sast.incremental`                | Controls whether the scan analyzes only code changes since the last scan or performs a full scan of the entire codebase.            | true / false               |
| `scan.config.sast.filter`                     | Includes or excludes specific files or folders from scanning using file patterns.                                                   |                            |
| `scan.config.sast.engineVerbose`              | Controls scan engine logging level by enabling debug output or standard logging.                                                    | true / false               |
| `scan.config.sast.languageMode`               | Defines whether scanning is optimized for a single primary language or multiple languages (default: multi).                         | primary / multi            |
| `scan.config.sast.fastScanMode`               | Enables or disables Fast Scan mode to reduce scan time by optimizing analysis performance.                                          | true / false               |
| `scan.config.sast.recommendedExclusions`      | Automatically excludes predefined non-relevant files and folders to speed up scanning and improve relevance.                        | true / false               |
| `scan.config.sast.lightQueries`               | Determines whether the scan uses lightweight queries focused on the most critical vulnerabilities instead of full standard queries. | true / false               |
| `scan.config.sast.incrementalChangeThreshold` | Sets the percentage of code changes that triggers a full scan instead of an incremental scan.                                       | 0.5 - 10 (intervals of .5) |
| `scan.config.sast.incrementalInBranch`        | Enables incremental scans for pull requests or branch scans instead of running full scans.                                          | true / false               |
| `scan.config.sast.compliance`                 | Filters scan results to include only findings mapped to specified compliance standards. See explanation below                       | `string`                   |
| `scan.config.sast.baseBranch`                 |                                                                                                                                     |                            |
| ℹ️**For project level only**                  | Specifies the branch used as the baseline reference for incremental scans.                                                          |                            |

</details>

<details>

<summary>SCA</summary>

| Parameter                                     | Description                                                                                                                             | Allowed Values            |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| `scan.config.sca.filter`                      | Includes or excludes specific files or folders from SCA scanning using file pattern filters (wildcards supported, regex not supported). |                           |
| `scan.config.sca.exploitablePath`             | Enables or disables analysis that determines whether vulnerable third-party dependencies are reachable from the source code.            | true / false              |
| `scan.config.sca.lastSastScanTime`            | Defines how many days a previous SAST scan can be reused for Exploitable Path analysis.                                                 | `integer`                 |
| `scan.config.sca.vulnerabilityComparisonMode` | Specifies whether new vulnerabilities are determined by comparison across the entire project or only within the scanned branch.         | branchBased / projectWide |
| `scan.config.sca.javaLanguageVersion`         | Sets the Java version used for dependency resolution in Gradle package scans.                                                           | `integer`                 |
| `scan.config.sca.useUvResolution`             | Uses the UV package manager instead of pip for Python dependency resolution.                                                            | 'true'/'false'            |
| `scan.config.sca.pythonLanguageVersion`       | Sets the Python version used for dependency resolution in pip and Poetry package scans.                                                 |                           |

</details>

<details>

<summary>IaC Security</summary>

| Parameter                    | Description                                                                                                                   | Allowed Values |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------- |
| `scan.config.kics.platforms` | Limits IaC scans to queries relevant only to the specified infrastructure platforms provided as a comma-separated list.       |                |
| `scan.config.kics.filter`    | Includes or excludes specific files or folders from IaC security scanning using wildcard file patterns (regex not supported). |                |
| `scan.config.kics.presetId`  | Defines the specifc preset of queries to run in IaC scans. Must be a valid UUID.                                              |                |

</details>

<details>

<summary>Container Security</summary>

| Parameter                                     | Description                                                                                               | Allowed Values |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------- |
| `scan.config.containers.packagesFilter`       | Excludes packages matching a regex pattern from cloud analysis while still listing them in scan results.  |                |
| `scan.config.containers.filesFilter`          | Includes or excludes specific files and folders from container scans using allow/block wildcard patterns. |                |
| `scan.config.containers.imagesFilter`         | Filters scanned container images by image name and/or tag using include or exclude wildcard patterns.     |                |
| `scan.config.containers.nonFinalStagesFilter` | Controls whether only final-stage Docker build images are scanned by excluding intermediate build stages. |                |

</details>

<details>

<summary>API Security</summary>

| Parameter                          | Description                                                                                                                   | Allowed Values |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------- |
| `scan.config.apisec.swaggerFilter` | Includes or excludes specific files or folders from the scanning process, using wildcard file patterns (regex not supported). |                |

</details>

<details>

<summary>Secret Detection</summary>

| Parameter                                   | Description                                                                                                        | Allowed Values |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | -------------- |
| `scan.config.microengines.gitCommitHistory` | Enables Secret Detection scanning of both source code and Git commit history instead of scanning source code only. | true / false   |

</details>

<details>

<summary>AI Supply Chain Security</summary>

| Parameter                 | Description                                                                                                                               | Allowed Values |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| `scan.config.aisc.filter` | Includes or excludes specific files or folders from AI Supply Chain Security scanning using wildcard file patterns (regex not supported). |                |

</details>

<details>

<summary>Checkmarx Fusion</summary>

| Parameter                      | Description                                        | Allowed Values                                   |
| ------------------------------ | -------------------------------------------------- | ------------------------------------------------ |
| `scan.config.ai.fusionEnabled` | Enables or disables the Checmarx Fusion scanner.   | `true` or`false`                                 |
| `scan.config.ai.llmModel`      | Specifies which model the Fusion scanner will run. | `opus-4.7`, `haiku-4.5`, `opus-5.0` or `opus5.5` |

</details>

<details>

<summary>GIT</summary>

| Parameter                         | Description | Allowed Values |
| --------------------------------- | ----------- | -------------- |
| `scan.handler.git.repository`     |             | `string`       |
| `scan.handler.git.token`          |             |                |
| `scan.handler.git.sshKey`         |             |                |
| `scan.handler.git.skipSubModules` |             |                |

</details>

<details>

<summary>PLUGINS</summary>

| Parameter                                 | Description                                                                   | Allowed Values |
| ----------------------------------------- | ----------------------------------------------------------------------------- | -------------- |
| `scan.config.plugins.ideScans`            |                                                                               |                |
| ℹ️ **For tenant level only**              | Allows developers to perform scans on their projects straight from their IDEs | true / false   |
| `scan.config.plugins.aiGuidedRemediation` |                                                                               |                |
| ℹ️ **For tenant level only**              | Enables Ai Security Champion                                                  | true / false   |

</details>

<details>

<summary>Applications</summary>

| Parameter                                                  | Description                                                               | Allowed Values |
| ---------------------------------------------------------- | ------------------------------------------------------------------------- | -------------- |
| `scan.config.applications.enforceRulesPermission`          |                                                                           |                |
| ℹ️ **For tenant level only**                               | Allows admins to enforce permissions for project-application associations | true / false   |
| `scan.config.applications.enforceProjectWithApplicationDA` |                                                                           |                |
| ℹ️ **For tenant level only**                               |                                                                           |                |
| ℹ️ **Applies only to tenants with DA Phase 1**             | Blocks any action that would leave a project with zero app associations   | true / false   |

</details>

#### Compliance Filtering

The `scan.config.sast.compliance` parameter is used to filter which compliance standards are included in the scan results. By default, all supported compliances are returned. If you would like to limit the compliances returned, you can set this parameter and specify an array of compliances to **include**. This filter applies to the results shown in the UI on the Project Overview page as well as to the results returned in the Results Summary API. This can be configured on the tenant level or on the project level for a specific project. You can enter the value as "All" for all compliances or "\[]" for no compliances

<details>

<summary>Supported compliance standards</summary>

ASD STIG 4.10 CWE top 25 FISMA 2014 MOIS(KISA) Secure Coding 2021 NIST SP 800-53 OWASP Top 10 2013 OWASP Top 10 2017 OWASP Top 10 2021 OWASP API Top 10 2023 PCI DSS v3.2.1 PCI DSS v4.0 SANS top 25

</details>

##### Sample Request Body Tenant Level

```json
[
  {
    "key": "scan.config.sast.compliance",
    "name": "compliance",
    "category": "sast",
    "originLevel": "Tenant",
    "value": "[\"ASD STIG 4.10\", \"CWE top 25\", \"FISMA 2014\"]",
    "valueType": "Multi",
    "allowOverride": true
  }
]
```

##### Sample Request Body Project Level

```json
[
  {
    "key": "scan.config.sast.compliance",
    "name": "compliance",
    "category": "sast",
    "originLevel": "Project",
    "value": "[\"ASD STIG 4.10\", \"CWE top 25\", \"FISMA 2014\"]",
    "valueType": "Multi",
    "allowOverride": false
  }
]
```

### Permissions

Each operation requires a permission:

* `GET /tenant`: `view-tenant-params`
* `PATCH /tenant` and `DELETE /tenant`: `update-tenant-params`
* `GET /project`: `view-project-params`
* `PATCH /project` and `DELETE /project`: `update-project-params`
* `GET /scan`: `view-scans`

### Scan Configuration Endpoints Summary

| API                                     | Method | Endpoint   | Description                                                                                                                                   |
| --------------------------------------- | ------ | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Configuration**                       |        |            |                                                                                                                                               |
| Retrieve tenant configuration           | GET    | `/tenant`  | Get a list of all settings that apply on the tenant account level.                                                                            |
| Update tenant configuration             | PATCH  | `/tenant`  | Add new configuration settings or edit existing settings on the tenant level.                                                                 |
| Delete tenant configuration parameters  | DELETE | `/tenant`  | Delete the configuration for one or more parameters of the tenant.                                                                            |
| Retrieve project configuration          | GET    | `/project` | Get a list of all settings that apply to the specified project on the project level.                                                          |
| Update project configuration            | PATCH  | `/project` | For each parameter that you would like to add or edit for the specified project, submit an object that specifies the parameter configuration. |
| Delete project configuration parameters | DELETE | `/project` | Delete the configuration for one or more parameters for the specified project.                                                                |
| Retrieve scan configuration             | GET    | `/scan`    | Get a list of all settings that apply to the specified scan.                                                                                  |
