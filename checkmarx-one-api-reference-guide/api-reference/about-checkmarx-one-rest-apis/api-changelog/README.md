# api changelog

This changelog tracks updates to the Checkmarx One APIs. The dates listed indicate when the changes were documented in this Reference Guide and may not correspond precisely to the dates when they were implemented in the platform.

{% hint style="info" %}
In addition, a separate [API Documentation Alignment](/broken/pages/531a5c6ac246542428074c80cb7b55908ff5f38a) changelog tracks documentation updates made as part of an ongoing initiative to align this Reference Guide with the current state of the Checkmarx APIs. Those updates do not necessarily correspond to recent changes in the platform.
{% endhint %}

{% updates format="full" %}
{% update date="2026-12-01" %}
## SCA Private Registry Configuration Management API

**Base path:** `/api/sca/registries-configuration`

We are now enforcing the need for `runtime-cloud` permissions in order to use the SCA Private Registry Configuration Management APIs. The required permissions are as follows:

* `GET`: `view-runtime-cloud`
* `POST`: `create-runtime-cloud`
* `PATCH`: `update-runtime-cloud`
* `DELETE`: `delete-runtime-cloud`

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/93cfo1pz55mk8-sca-private-registry-configuration-management-api)
{% endupdate %}

{% update date="2026-12-01" %}
## Applications Service REST API

**Base path:** `/api/applications`

The following new endpoints have been added:

* `POST /{id}/projects`
* `DELETE /{id}/projects`
* `GET /{id}/rules`
* `POST /{id}/rules`
* `PUT /{id}/rules/{rule-id}`
* `DELETE /{id}/rules/{rule-id}`

The following endpoints have been removed. Use the `/{id}/rules` endpoints instead:

* `GET /{id}/project-rules`
* `POST /{id}/project-rules`
* `GET /{id}/project-rules/{rule-id}`
* `PUT /{id}/project-rules/{rule-id}`
* `DELETE /{id}/project-rules/{rule-id}`

In `POST /` and `PUT /{id}`:

* Added the optional `projectIds` parameter. Projects can now be associated directly (`projectIds`), based on `rules`, or both in the same request.

**Purpose:** Enables you to associate projects with an application directly or based on rules, and to add or remove direct associations for an existing application.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/6d3d106ff95f3-applications-service-rest-api-direct-association-with-rules)
{% endupdate %}

{% update date="2026-12-01" %}
## Projects Service REST API

**Base path:** `/api/projects`

The following new endpoints have been added:

* `POST /{id}/applications`
* `DELETE /{id}/applications`

In `POST /`:

* Added the optional `applicationIds` parameter, to associate the project with applications.

In `GET /` and `GET /{id}`:

* The response now includes `applicationIds`, the applications that the project is associated with, directly or based on rules.

**Purpose:** Enables you to associate projects with applications directly, and to add or remove those associations for an existing project.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/ry3bnvw1ikz2h-projects-service-rest-api)
{% endupdate %}

{% update date="2026-11-01" %}
## Bring Your Own Results (BYOR) Service REST API

**Base path:** `/api/v2/byor`

The following endpoint has been deprecated:

* `POST /api/byor/imports`

It is replaced with the new endpoint:

* `POST /api/v2/byor/imports`

The following new endpoints have also been added:

* `GET /api/v2/byor/imports`
* `DELETE /api/v2/byor/imports/{import_id}`
* `GET /api/v2/byor/imports/{import_id}/results`
* `PUT /api/v2/byor/imports/{import_id}/results/triages`
* `GET /api/v2/byor/imports/summaries`
* `GET /api/v2/byor/imports/latest`
* `GET /api/v2/byor/results/changelog`
* `GET /api/v2/byor/aggregate`

In `POST /api/v2/byor/imports`:

* The import is now processed asynchronously, and the endpoint returns `202 Accepted` instead of `200`.

**Purpose:** Enables you to list, filter, and delete imports, retrieve the imported results and their summaries, and triage results in bulk (state, severity, and comment) while reviewing the triage changelog.

_See documentation_
{% endupdate %}

{% update date="2026-11-01" %}
## Scan Configuration Service

**Base path:** `/api/configuration`

New endpoint:

* `DELETE /tenant`

**Purpose:** Deletes one or more configuration parameters set at the tenant level, so that a higher-level setting or the default value applies.

_See documentation_
{% endupdate %}

{% update date="2026-11-01" %}
## Cloud Insights Enrichment Service REST API

**Base path:** `/api/cnas`

New endpoint:

* `GET /accounts/{id}/logs/{logId}`

**Purpose:** Retrieves the details of a specific account log event, including the operation that was performed.

_See documentation_
{% endupdate %}

{% update date="2026-11-01" %}
## AI Remediation REST API

**Base path:** `/api/remediation`

The following endpoint has been deprecated:

* `POST /api/remediation/remediate`

It is replaced with the new endpoint:

* `POST /api/remediation/v2/remediate`

The following new endpoints have also been added:

* `GET /api/remediation/remediation-details/{scan_id}`
* `GET /api/remediation/remediation/{remediation_id}/export`

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/6c1798589284b-ai-remediation-rest-api)
{% endupdate %}

{% update date="2026-11-01" %}
## Uploads Service REST API

**Base path:** `/api/uploads`

Four new endpoints for uploading large files in multiple parts:

* `POST /start-multipart-upload`
* `POST /multipart-presigned`
* `POST /complete-multipart-upload`
* `POST /abort-multipart-upload`

**Purpose:** Enables you to upload large ZIP archives in multiple parts, instead of in a single upload.

_See documentation_
{% endupdate %}

{% update date="2026-11-01" %}
## AI Triage REST API

**Base path:** `/api/ai-triage`

The following endpoints have been deprecated:

* `POST /api/ai-triage/triage`
* `GET /api/ai-triage/triage/{project_id}/{group_id}`

They are replaced with the new endpoints:

* `POST /api/ai-triage/v2/triage`
* `GET /api/ai-triage/v2/triage/{project_id}/{group_id}`

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/4efb56323bf3b-ai-triage-rest-api)
{% endupdate %}

{% update date="2026-11-01" %}
## DAST Results Service REST API

**Base path:** `/api/dast/mfe-results`

Many new endpoints for alert-level results, result instances and screenshots, and manual findings. Documentation for the existing endpoints was also updated (filtering, sorting, paging, permissions, and response codes).

**New endpoints (22):**

### Scan Results

* `GET /results/environment/{environment_id}/{scan_id}/alert_level` – Retrieve alert-level results
* `GET /results/environment/{environment_id}/{scan_id}/alert_level/group` – Retrieve grouped alert-level results
* `GET /results/environment/{environment_id}/{scan_id}/alert/{alert_id}/info` – Retrieve alert info
* `GET /results/environment/{environment_id}/{scan_id}/alert/{alert_id}/instances` – Retrieve instances of an alert
* `GET /sitestree/{environment_id}/{scan_id}` – Retrieve scan sites tree

### Result Instances

* `GET /results/{scan_id}/environment/{environment_id}/instance/{similarity_id_2}` – Retrieve instance data
* `GET /results/environment/{environment_id}/instance/{similarity_id_2}/screenshots` – Retrieve vulnerability instance screenshots
* `POST /results/environment/{environment_id}/instance/{similarity_id_2}/screenshots` – Upload vulnerability instance screenshots
* `DELETE /results/environment/{environment_id}/instance/{similarity_id_2}/screenshots` – Delete vulnerability instance screenshots

### Manual Findings

* `POST /results/{environment_id}/{scan_id}/manual_findings` – Create manual findings batch
* `POST /results/environment/{environment_id}/{scan_id}/manual_findings/unlink` – Unlink manual findings batch
* `PUT /results/environment/{environment_id}/{scan_id}/manual_findings/alert` – Update manual finding alert
* `PUT /results/environment/{environment_id}/{scan_id}/manual_findings/instance` – Update manual finding instance
* `DELETE /results/environment/{environment_id}/{scan_id}/manual_findings/alerts` – Delete manual alerts
* `DELETE /results/environment/{environment_id}/{scan_id}/manual_findings/{alert_id}/instances` – Delete manual instances

### Manual Findings Results

* `GET /results/environment/{environment_id}/{scan_id}/manual_findings` – Retrieve manual findings results
* `GET /results/environment/{environment_id}/{scan_id}/manual_findings/group` – Retrieve grouped manual findings results
* `GET /results/environment/{environment_id}/{scan_id}/manual_findings/alert_level` – Retrieve manual findings alert-level results
* `GET /results/environment/{environment_id}/{scan_id}/manual_findings/alert_level/group` – Retrieve grouped manual findings alert-level results
* `GET /results/environment/{environment_id}/{scan_id}/manual_findings/alert/{alert_id}/info` – Retrieve manual alert info
* `GET /results/environment/{environment_id}/{scan_id}/manual_findings/instance/{instance_id}/info` – Retrieve manual instance info
* `GET /results/environment/{environment_id}/{scan_id}/manual_findings/instance/{instance_id}/screenshots` – Retrieve manual instance screenshots

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/qk81mcfw8fxg5-dast-results-service-rest-api)
{% endupdate %}

{% update date="2026-11-01" %}
## AISC Results Predicates Service API

**Base path:** `/api/ai-sc/triage`

New API with four endponts:

* `POST /assets`
* `GET /assets/project-history/{projectId}/{assetId}`
* `POST /evidences`
* `GET /evidences/history/{projectId}/{evidenceId}`

**Purpose:** Enables you to manage triage decisions for AI supply chain assets and their occurrences in source code.

_See documentation_
{% endupdate %}

{% update date="2026-11-01" %}
## Feedback Apps REST API

**Base path:** `/api/feedback-app`

* `GET /v2/profiles` has been deprecated and replaced with `GET /v3/profiles`
* Added new endpoint `GET /profiles/{profileId}/projects`

**Purpose:** Improves performance and reduces response sizes when retrieving Feedback Profiles with large numbers of assigned projects.

_See documentation_
{% endupdate %}

{% update date="2026-10-01" %}
## Code Repository Project Import Service REST API

**Base path:** `/api/repos-manager/scm-projects`

In `POST /`:

* `azure` is no longer supported by this API.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/5yefdw9pm675i-import-code-repository)
{% endupdate %}

{% update date="2026-10-01" %}
## AI Agents Coordinator

**Base path:** `/api/ai-agents-coordinator`

New API with two groups of endponts:

* `GET /configuration`
* `PUT /configuration`
* `GET /projects/{project_id}/configuration`
* `PUT /projects/{project_id}/configuration`
* `GET /history`
* `GET /history/fieldValues`
* `GET /history/export/csv`

**Purpose:** Enables users to configure automatic and manual AI Triage and Remediation at the account and project levels, and retrieve, filter, and export the execution history of automated actions.

_See documentation_
{% endupdate %}

{% update date="2026-10-01" %}
## Risk Orchestration Service REST API

**Base path:** `/api/risks`

The following endpoint has been deprecated:

* `GET /api/risks/ai-insights`
{% endupdate %}

{% update date="2026-10-01" %}
## SCA Global Inventory REST API

**Base path:** `/api/sca/global-inventory`

New API with three endponts:

* `GET /packages/search`
* `GET /risks/search`
* `GET /licenses/search`

**Purpose:** Use these endpoints to search, filter, sort, and page through SCA Global Inventory data.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/e690992a23898-sca-global-inventory-rest-api)
{% endupdate %}

{% update date="2026-10-01" %}
## Sast Metadata Service REST API

**Base path:** `/api/sast-metadata`

Added a new set of endpoints:

* `GET /default-file-exclusion-config`
* `GET PATCH /file-exclusion-config`
* `GET PATCH DELETE /{project-id}/file-exclusion-config`

**Purpose:** Enables granular control of SAST scanner file exclusions.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/jozak918mtqv6-sast-metadata-service-rest-api)
{% endupdate %}

{% update date="2026-08-01" %}
## Results Overview Service REST API

**Base path:** `/api/results-overview`

This API is no longer supported. It has been replaced by Projects Overview.
{% endupdate %}

{% update date="2026-08-01" %}
## Audit Event Processor REST API

**Base path:** `/api/audit-events`

Audit trail logs now include the `apisec-results.update` event.

**Purpose:** Provides full visibility into API Security result triage activity , including changes to severity, state, before and after comparisons, etc.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/mmd4g6c94hu2t-audit-event-processor-rest-api)
{% endupdate %}

{% update date="2026-08-01" %}
## SAST Results Predicates API

**Base path:** `/api/sast-results-predicates`

Added two new endpoints:

* `GET /`.
* `POST /attack-vector`

**Purpose:** You can now create and retrieve predicates for vulnerability instances that share the same attack vector.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/wx3wkebv1gpmy-sast-results-predicates-api)
{% endupdate %}

{% update date="2026-07-01" %}
## Access Management Service Phase 1

**Base path:** `/api/access-management`

Added new endpoint:

* `GET /api/access-management/resources-for`

**Purpose:** Get a list of resources to which a specific entity is assigned.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/1eq6c1t0gqayu-retrieve-resources)
{% endupdate %}

{% update date="2026-07-01" %}
## Improved Reports Service REST API

**Base path:** `/api/reports/v2`

The API now supports two additional reports:

* **AI-BOM Scan Report**
* **Application SBOM Report**

In addition, CycloneDX output for these report has been upgraded from v1.6 to v1.7.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/ci2py4oc7hlt3-improved-reports-service-rest-api)
{% endupdate %}

{% update date="2026-07-01" %}
## AI Remediation REST API

**Base path:** `/api/remediation`

New API with two endpoints:

* `POST /api/remediation/remediate`
* `GET /api/remediation/remediation-details/{scan_id}/{result_id}`

**Purpose:** Enables you to submit vulnerabilities for AI-powered remediation and retrieve the resulting remediation details.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/6c1798589284b-ai-remediation-rest-api)
{% endupdate %}

{% update date="2026-07-01" %}
## AI Triage REST API

**Base path:** `/api/ai-triage`

New API with two endpoints:

* `POST /api/ai-triage/triage`
* `GET /api/ai-triage/triage/{project_id}/{group_id}`

**Purpose:** Enables you to submit vulnerabilities for AI-powered triage and retrieve the resulting analysis.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/4efb56323bf3b-ai-triage-rest-api)
{% endupdate %}

{% update date="2026-07-01" %}
## Risk Orchestration Service REST API

**Base path:** `/api/risks`

New API with three endpoints:

* `GET /api/risks`
* `GET /api/risks/ai-insights`
* `GET /api/risks/aggregate`

**Purpose:** Provides a unified view of security findings for a project across all supported scanning engines.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/yegi21n86yokr-risk-orchestration-service-rest-api)
{% endupdate %}

{% update date="2025-07-01" %}
## Code Repository Management REST API

**Base path:** `/api/repos-manager`

Added new endpoint with:

* `POST /projects/{projectId}/disconnect`

**Purpose:** Disconnects a Checkmarx One Code Repository Integration project from its SCM repository and converts it to a manual project.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/cc3e133847fa7-disconnect-project-from-scm)
{% endupdate %}

{% update date="2026-07-01" %}
## SCA Package Risk Intelligence REST API

**Base path:** `/api/v1`

New API with two endpoints:

* `POST /Packages/risks`
* `GET /Packages/{type}/{name}/{packageVersion}/remediation/{cve}`

**Purpose:** Provides endpoints for retrieving vulnerability and malware risk data for multiple open source packages, as well as package upgrade recommendations from the Checkmarx Risk Intelligence database.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/2d43fd6a40707-sca-package-risk-intelligence-rest-api)
{% endupdate %}

{% update date="2026-06-01" %}
## Audit Event Processor REST API

**Base path:** `/api/audit-events`

Audit trail logs now include the `sast-result.update` event.

**Purpose:** Provides full visibility into SAST result triage activity , including changes to severity, state, before and after comparisons, etc.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/mmd4g6c94hu2t-audit-event-processor-rest-api)
{% endupdate %}

{% update date="2026-06-01" %}
## Policy Management Service REST API

**Base path:** `/api/policy_management_service_uri`

Added new endpoint: `GET /policy_violations`

**Purpose:** Retrieve policy violations for a specific scan for SCA packages and SAST findings.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/8wtughrztsh69-retrieve-policy-violations)
{% endupdate %}

{% update date="2026-05-01" %}
## Secrets and Repo Health Results Predicates Service API

**Base path:** `/api/micro-engines`

New API with two endpoints:

* `GET /read/predicates/{similarity-id}`
* `POST /write/predicates`

**Purpose:** You can now retrieve and update predicates for the Secret Detection and Repo Health scanners.

_See_ [_documentation_](hhttps://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/e1ab4bdee794c-secrets-and-repo-health-results-predicates-service-api)
{% endupdate %}

{% update date="2026-05-01" %}
## DAST Scans Service REST API

**Base path:** `/api/dast/scans`

Added new endpoint: `POST /publicScan`

**Purpose:** Enables scanning a preconfigured environment without needing to attach a ZAP configuration file.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/94a69e879c699-run-a-public-scan)
{% endupdate %}

{% update date="2026-04-01" %}
## Projects Service REST API

**Base path:** `/api/projects`

In `PATCH /{id}`:

Updated `tags` and `groups` to align with other fields—submitted values now overwrite existing data instead of appending.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/bea4b99487217-update-specific-project-fields)
{% endupdate %}

{% update date="2026-04-01" %}
## Code Repository Project Import Service REST API

**Base path:** `/api/repos-manager/scm-projects`

In `POST /`:

* New value `azure` has been added for the `type` field in the request body.

**Purpose:** You can now create Checkmarx code repository projects by importing code repositories from Azure DevOps (ADO).

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/5yefdw9pm675i-import-code-repository)
{% endupdate %}

{% update date="2026-04-01" %}
## AI Supply Chain Results Service REST API

**Base path:** `/api/ai-sc/reader`

New API with two endpoints:

* `GET /scans/{scanId}/results`
* `GET /scans/{scanId}/results/aggregate`

**Purpose:** Use this API to retrieve AI supply chain results identified in a specific scan for a given project.

_See documentation_
{% endupdate %}

{% update date="2026-03-01" %}
## Policy Management Service REST API

**Base path:** `/api/policy_management_service_uri`

Added new endpoint with two methods:

* `PUT DELETE /policies/projects/{policyId}`

**Purpose:** You can now assign and unassign projects to/from a specific policy via API.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/3w318u3l57yzk-policy-management-service-rest-api)
{% endupdate %}

{% update date="2026-02-01" %}
## Analytics REST API

**Base path:** `/api/data_analytics`

In `POST /`:

Added support for DAST, Container Security, Secret Detection, and Repository Health scanners.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/le3565cz71hb1-retrieve-analytics-kpi-data)
{% endupdate %}

{% update date="2026-02-01" %}
## Reports Service REST API

**Base path:** `/api/reports`

In `POST /`:

* Added new `microengines` value in the `scanners` array within the `data` object.
* The API now treats values in the `scanners` array within the `data` object as case-sensitive.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/7bf86350cfe72-create-a-report)
{% endupdate %}

{% update date="2026-02-01" %}
## Scans Service REST API

**Base path:** `/api/scans`

In `POST /`:

* New value `confluence` added to the `type` field in the request body.
* A corresponding `handler` object introduced for Confluence scans.
* Added `gitCommitHistory` configuration parameter to the microengines scanner.

**Purpose:** Secret Detection scans can now run on Confluence spaces, including repository commit history.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/i20w1fceb1l15-run-a-scan)
{% endupdate %}

{% update date="2026-02-01" %}
## DAST Scans Service REST API

**Base path:** `/api/dast/scans`

Many important updates to field names and schema structures.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/pzj8a9124pybu-dast-scans-service-rest-api)
{% endupdate %}

{% update date="2026-02-01" %}
## DAST Results Service REST API

**Base path:** `/api/dast/mfe-results`

Many important updates to field names and schema structures.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/qk81mcfw8fxg5-dast-results-service-rest-api)
{% endupdate %}

{% update date="2026-01-01" %}
## Code Repository Project Import Service REST API

**Base path:** `/api/repos-manager/scm-projects`

In `POST /`:

* New value `githubApp` has been added for the `type` field in the request body.

**Purpose:** You can now create Checkmarx code repository projects by importing code repositories via GitHub Apps.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/5yefdw9pm675i-import-code-repository)
{% endupdate %}

{% update date="2026-01-01" %}
## Code Repository Project Conversion Service REST API

**Base path:** `/api/repos-manager`

In `POST /project-conversion`:

* New value `githubApp` has been added for the `scmType` field in the request body.

**Purpose:** You can now migrate existing manual projects in Checkmarx One to become Code Repository Integration projects using GitHub Apps.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/8tylyjxp4i41x-convert-a-project)
{% endupdate %}

{% update date="2025-12-01" %}
## Code Repository Management REST API

**Base path:** `/api/repos-manager`

Added new endpoint with four methods:

* `GET POST PUT DELETE /protected-branches`

**Purpose:** Manage the protected branches specified in a Checkmarx One code repository project configuration.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/nvuhbva8zy6tp-retrieve-protected-branches)
{% endupdate %}

{% update date="2025-11-01" %}
## 🆕 SCA Private Registry Configuration Management API

**Base path:** `/api/sca/registries-configuration`

New API with multiple endpoints.

**Purpose:** Enables management of how Checkmarx One connects to private repositories: create configurations, create configuration tags, and associate or disassociate configurations with Checkmarx One projects or configuration tags.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/93cfo1pz55mk8-sca-private-registry-configuration-management-api)
{% endupdate %}

{% update date="2025-11-01" %}
## 🆕 Container Security – Management of Risk REST API

**Base path:** `/api/containers/triage/triage`

New API with four endpoints:

* `POST /package-update`
* `POST /triage-history/{projectId}/{scanId}`
* `POST /vulnerability-update`
* `POST /image-update`

**Purpose:** Triage results and view triage logs for the Container Security scanner.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/edaef68ea121c-container-security-management-of-risk-rest-api)
{% endupdate %}

{% update date="2025-10-01" %}
## 🆕 Preset Management Generic API

**Base path:** `/api/preset-manager`

New API with five endpoints:

* `GET POST /{scanner}/presets`
* `GET PUT DELETE /{scanner}/presets/{id}`
* `POST /{scanner}/presets/{id}/clone`
* `GET /{scanner}/query-families`
* `GET /{scanner}/query-families/{query-family}/queries`

**Purpose:** Create, read, clone, and manage scan presets.

Replaces deprecated `/api/presets`.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/5913e9f3d4444-preset-management-generic-api)
{% endupdate %}

{% update date="2025-09-25" %}
## 🆕 SAST Results Comparison REST API

**Base path:** `/api/scans-compare/sast`

New API with one endpoint:

* `GET /status`

**Purpose:** Provides a consistent method for comparing results between two SAST scans using aggregate totals, unlike the existing detailed comparison API.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/80e01a42ae81c-sast-results-comparison-rest-api)
{% endupdate %}

{% update date="2025-09-01" %}
## Cloud Insights Enrichment Service

**Base path:** `/api/cnas`

Added new endpoint:

* `POST /v2/accounts/{id}/enrich`

**Purpose:** Initiates the Cloud Insights Enrichment process.

Replaces `POST /api/accounts/{id}/enrich`.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/e58b691h86nj6-run-cloud-insights-enrichment-async)
{% endupdate %}

{% update date="2025-07-01" %}
## Projects Service REST API

**Base path:** `/api/projects`

Added new method:

* `PATCH /{id}`

**Purpose:** Change or add project details by submitting only the fields to be updated.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/bea4b99487217-update-specific-project-fields)
{% endupdate %}

{% update date="2025-07-01" %}
## Applications Service REST API

**Base path:** `/api/applications`

Added new method:

* `PATCH /{id}`

**Purpose:** Change or add application details by submitting only the fields to be updated.

_See_ [_documentation_](https://checkmarx.stoplight.io/docs/checkmarx-one-api-reference-guide/branches/main/7766893e26988-update-specific-application-fields)
{% endupdate %}
{% endupdates %}
