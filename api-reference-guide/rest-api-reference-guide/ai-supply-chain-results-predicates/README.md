# AI Supply Chain Results Predicates

## AI Supply Chain Results Predicates

## Overview

The **Checkmarx One AI Supply Chain (AISC) Results Predicates API** enables you to manage triage decisions for AI supply chain assets and their occurrences in source code. You can update triage statuses and retrieve the history of triage actions.

The API supports two levels of triage:

* **Assets:** AI/ML packages, models, datasets, and libraries identified in your projects.
* **Evidences:** Specific locations in source code where an asset is referenced or used.

Triage decisions can be applied at different scopes, allowing you to manage assets across an entire tenant, within selected projects, or at individual evidence levels within a project.

### Managing Triage

#### Asset Triage

Asset triage enables you to manage the status of an entire asset at either of the following scopes:

* **Tenant:** Applies the triage decision to the asset across all projects in the tenant.
* **Project:** Applies the triage decision to the asset only within selected projects.

#### Evidence Triage

Evidence triage enables you to manage individual occurrences of an asset in a specific project without changing the triage status of the entire asset.

For example, you can mute an asset reference in one file while continuing to monitor occurrences of the same asset elsewhere in the project.

#### Asset and Evidence Statuses

Assets and evidence occurrences support the following triage statuses:

* **Monitored:** The asset or evidence is actively monitored, and associated alerts are surfaced.
* **Muted:** Associated findings are suppressed from alerts and reporting.
* **Snoozed:** Associated findings are temporarily suppressed until the specified expiration date (`snoozeEndDate`), after which monitoring resumes.

### Triage History

The API also enables you to retrieve the history of triage actions for assets and evidence occurrences.

History records include the changes made, previous and updated values, the user associated with the action, comments, and timestamps. These records provide an audit trail of triage decisions.

### Typical Workflow

1. **Get an access token.** Generate a JWT access token with the Authentication API, and send it in the `Authorization` header of every call.
2. **Find your IDs.** You need the `projectId` of the project you want to triage in and the `scanId` of the scan you want to review.
3. **List the scan results.** Call `GET /scans/{scanId}/results` on the AI Supply Chain results API, passing `projectId` so the current triage status is included. Copy the `assetId` and `evidenceKey` of the findings you want to triage.
4. **Triage whole assets.** Call `POST /assets`. Use scope `Tenant` with `assetIds` to change an asset across all projects, or scope `Project` with `entries` of `assetId` and `projectId` pairs. Set `status` to `Monitored`, `Muted`, or `Snoozed`, and add a future `snoozeEndDate` when snoozing.
5. **Triage specific evidences.** Call `POST /evidences` with `projectIds` and an `assets` list, where each asset has its `assetId` and the `evidenceIds` (the `evidenceKey` values) to change.
6. **Check the history.** Call `GET /assets/project-history/{projectId}/{assetId}` or `GET /evidences/history/{projectId}/{evidenceId}` to review the changes. Percent-encode each `#` in an `assetId` as `%23`.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
