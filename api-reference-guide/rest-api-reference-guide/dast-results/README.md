# DAST Results

These APIs are used for viewing and managing the results (risks) that were identified by DAST scans run in your account. You can:

* Retrieve results at the alert or instance levels, including grouped counts, detailed result data, and the sites tree of a scan.
* Update the severity, state, and notes of results.
* Upload, view, and delete screenshots attached to result instances.
* Create, update, view, and delete manually added findings for a scan.

To create Environments and run scans, use DAST Scans APIs.

<details>

<summary>About Checkmarx DAST (Dynamic Application Software Testing)</summary>

**Checkmarx DAST** (Dynamic Application Security Testing) is a language-agnostic security testing tool designed to identify vulnerabilities and security flaws in web applications and APIs by simulating real-world attacks. Integrate and automate DAST as part of your CI/CD process to ensure your applications are always dynamically tested in your runtime environment before being pushed to production.

DAST identifies the vulnerabilities in the code that attackers may exploit and fixes them before real-world attackers exploit them, saving time and money on repairs after a potential attack. DAST is useful for detecting server or database misconfigurations that affect web application security during runtime and can also catch authentication and encryption issues allowing unauthorized access.

Use Checkmarx DAST to enhance the security of your web applications and APIs and conduct dynamic tests to identify and address vulnerabilities not apparent in static code analysis. Quickly prevent potential security breaches and data leaks, protect your organization's sensitive information, and maintain your customers' trust.

Five competitive benefits of using Checkmarx DAST include:

* **Real-time Analysis**: Checkmarx DAST evaluates applications while running, providing up-to-date results and detecting vulnerabilities that might arise due to recent changes or updates.
* **Accuracy**: Checkmarx DAST's advanced scanning capabilities help reduce false positives, ensuring that identified vulnerabilities are legitimate security risks that require attention.
* **Comprehensive Coverage**: Checkmarx DAST covers a wide range of web applications and API frameworks, enabling you to assess various parts of your applications effectively.
* **Integration Capabilities**: Checkmarx DAST seamlessly integrates with existing development and security workflows, making it easier for teams to incorporate security testing into their development process.
* **Reporting and Analytics**: Checkmarx DAST offers detailed reports and analytics, helping you better understand the security posture of your applications and prioritize remediation efforts efficiently.

</details>

<details>

<summary>Acceptable Use Policy for DAST</summary>

Customer may not use the service in any manner that:

* Is malicious or breaches any law or regulation;
* Infringes any third party's rights, including but not limited to intellectual property rights;
* Causes injury or damage to Checkmarx or any other person or entity;
* Scans or tests any server, site, or application that is not owned or controlled by Customer;
* Scans or tests any live production environment without the express knowledge of, and permission, from the owner(s) and operator(s) of the environment(s);
* Results in unauthorized access to a third party's data, systems, or assets;
* Disrupts, damages, disables, circumvents, or overburdens any aspect of the Service or any third party's systems or IT infrastructure;
* Violates any of the terms and conditions of any legal agreement between Customer and any other person or entity; or
* Would create liability for Checkmarx or its affiliates.

The customer represents and warrants that:

* Use of the tool by Customer or its users shall not violate this AUP;
* Each user of the tool has the authority to initiate scanning of the systems and assets selected;
* The customer is solely responsible for any outcomes from using the tool, including but not limited to disruption to or compromise of systems, corruption to or loss of data; and
* Customer maintains sufficient backup and disaster recovery procedures in case of any system compromise or business interruption arising from the Customer's use of the tool.

By using the DAST tool, the Customer acknowledges that use of the DAST tool is inherently risky and may cause significant disruptions or other negative effects to the systems or assets scanned. Customer agrees to indemnify, defend and hold harmless Checkmarx and its Affiliates, directors, officers, employees, and agents from and against any and all claims, demands, suits, losses, costs, expenses, fines, penalties, damages, or liabilities which arise from or related to any use of the tool in violation of this AUP by Customer or its users. Customer agrees to promptly notify Checkmarx in the event of any known claims, demands, or potential liabilities arising out of Customer's use of the tool.

</details>

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

### Workflow

The following are examples of standard workflows for using the scans APIs together with other Checkmarx One APIs to run scans and retrieve scan results.

**To create an Environment, run a scan and view results:**

1. Use `POST /api/dast/scans/environment` to create an Environment, taking note of the Environment ID.
2. Use `POST /api/dast/scans/scan`, specifying the Environment ID, to run a scan on the Environment. Take note of the Scan ID.
3. Use `GET /api/dast/mfe-results/results/{scan_id}`, specifying the Scan ID, to view the results (risks) identified by the scan. Take note of the Result ID for the results that you would like to analyze further.
4. Use `GET /api/dast/mfe-results/results/info/{result_id}/{scan_id}`, specifying the Scan ID and the Result ID of the relevant result (risk).

**To review the alerts found by a scan and drill down to the details:**

1. Use `GET /api/dast/mfe-results/results/environment/{environment_id}/{scan_id}/alert_level`, specifying the Environment ID and the Scan ID, to view the results of the scan grouped by alert. Take note of the `alert_similarity_id` of the alert that you would like to analyze further. To see counts per group, use the `.../alert_level/group` endpoint.
2. Use `GET /api/dast/mfe-results/results/environment/{environment_id}/{scan_id}/alert/{alert_id}/info`, specifying the alert similarity ID, to view the description and details of the alert.
3. Use `GET /api/dast/mfe-results/results/environment/{environment_id}/{scan_id}/alert/{alert_id}/instances` to list the instances of the alert. Take note of the `similarity_id_2` of the instance that you would like to analyze further.
4. Use `GET /api/dast/mfe-results/results/{scan_id}/environment/{environment_id}/instance/{similarity_id_2}` to view the data of the instance, such as its request, response, and evidence.

**To triage a result and attach evidence:**

1. Identify the instance (or the alert) to update, as described in the workflow above.
2. Use `POST /api/dast/mfe-results/changelog`, specifying the Environment ID, the Scan ID, the instance IDs (`id` in the results list, which is the same value as `similarity_id_2`), and the new `severity`, `state`, and/or `note`. To update all instances of an alert at once, set `type` to `alert`, provide the `alert_similarity_id`, and send an empty `similarityID2` array. To set a custom state, send its ID as `custom_state_id` instead of `state` (you can get the ID from Retrieve custom states).
3. Use `POST /api/dast/mfe-results/results/environment/{environment_id}/instance/{similarity_id_2}/screenshots` to upload screenshots for the instance as evidence. Use the `GET` and `DELETE` methods of the same endpoint to view or delete them.

**To add manual findings to a scan and manage them:**

1. Take note of the Environment ID and the Scan ID of the scan to which you want to add the findings (see the first workflow).
2. Use `POST /api/dast/mfe-results/results/{environment_id}/{scan_id}/manual_findings`, specifying the Environment ID and the Scan ID, to create a batch of manual findings for the scan.
3. Use `GET /api/dast/mfe-results/results/environment/{environment_id}/{scan_id}/manual_findings` to view the findings at the instance level, or `GET /api/dast/mfe-results/results/environment/{environment_id}/{scan_id}/manual_findings/alert_level` to view them grouped by alert. Take note of the ID of the alert (`id`) or instance (`risk_id`) that you would like to analyze further.
4. Use `GET /api/dast/mfe-results/results/environment/{environment_id}/{scan_id}/manual_findings/alert/{alert_id}/info` or `GET /api/dast/mfe-results/results/environment/{environment_id}/{scan_id}/manual_findings/instance/{instance_id}/info` to view the details of a specific alert or instance.
5. Use the `PUT` endpoints `.../manual_findings/alert` and `.../manual_findings/instance` to update a finding, the `DELETE` endpoints `.../manual_findings/alerts` and `.../manual_findings/{alert_id}/instances` to delete findings, and `POST .../manual_findings/unlink` to unlink a batch from the current scan or from future scans.

## DAST Results Endpoints Summary

### Scan Results

Retrieve the results (risks) identified by a scan, including grouped counts, alert-level views, alert details, the instances of an alert, and the scanned sites tree.

| API                                  | Method | Endpoint                                                                      | Description                                                                                   |
| ------------------------------------ | ------ | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Retrieve results                     | GET    | /results/{scan\_id}                                                           | Get information about results (risks) identified by a specific DAST scan.                     |
| Retrieve count of results by group   | GET    | /results/{scan\_id}/group                                                     | Get the count of results for each group, based on the specified parameters.                   |
| Retrieve alert-level results         | GET    | /results/environment/{environment\_id}/{scan\_id}/alert\_level                | Get results grouped by alert, with pagination, filtering, sorting, and search.                |
| Retrieve grouped alert-level results | GET    | /results/environment/{environment\_id}/{scan\_id}/alert\_level/group          | Get the count of alert-level results for each group, based on the specified group-by columns. |
| Retrieve alert info                  | GET    | /results/environment/{environment\_id}/{scan\_id}/alert/{alert\_id}/info      | Get the description and details of a specific alert, based on its alert similarity ID.        |
| Retrieve instances of an alert       | GET    | /results/environment/{environment\_id}/{scan\_id}/alert/{alert\_id}/instances | Get the instances of a specific alert, with pagination, filtering, sorting, and search.       |
| Retrieve scan sites tree             | GET    | /sitestree/{environment\_id}/{scan\_id}                                       | Get the tree of sites identified in a scan.                                                   |

### Result Instances

Retrieve the detailed data of a result or result instance (request, response, evidence), update the severity, state, and notes of results, and manage instance screenshots.

| API                                         | Method | Endpoint                                                                        | Description                                                                                                                        |
| ------------------------------------------- | ------ | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Retrieve detailed result info               | GET    | /results/info/{result\_id}/{scan\_id}                                           | Get detailed information about a specific result based on `result_id` and `scan_id`.                                               |
| Retrieve instance data                      | GET    | /results/{scan\_id}/environment/{environment\_id}/instance/{similarity\_id\_2}  | Get the data of a specific result instance, including request and response, `param`, `evidence`, and `other_info`.                 |
| Update results                              | POST   | /changelog                                                                      | Edit the attributes `severity`, `comments`, and/or `state` for a single result or as a batch action for several specified results. |
| Retrieve vulnerability instance screenshots | GET    | /results/environment/{environment\_id}/instance/{similarity\_id\_2}/screenshots | Get all screenshots attached to a vulnerability instance.                                                                          |
| Upload vulnerability instance screenshots   | POST   | /results/environment/{environment\_id}/instance/{similarity\_id\_2}/screenshots | Upload one or more screenshots for a vulnerability instance.                                                                       |
| Delete vulnerability instance screenshots   | DELETE | /results/environment/{environment\_id}/instance/{similarity\_id\_2}/screenshots | Delete screenshots from a vulnerability instance by ID.                                                                            |

### Manual Findings

Create, unlink, update, and delete manually added findings (alerts and instances) for a scan.

| API                            | Method | Endpoint                                                                                 | Description                                                                                         |
| ------------------------------ | ------ | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Create manual findings batch   | POST   | /results/{environment\_id}/{scan\_id}/manual\_findings                                   | Create a batch of manual findings (alerts, optionally with risks and instances) for a scan.         |
| Unlink manual findings batch   | POST   | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/unlink                | Unlink a manual findings batch from future scans, according to the given option.                    |
| Update manual finding alert    | PUT    | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/alert                 | Update a manual finding alert.                                                                      |
| Update manual finding instance | PUT    | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/instance              | Update a manual finding instance, and optionally add or remove its screenshots in the same request. |
| Delete manual alerts           | DELETE | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/alerts                | Delete manual finding alerts and all of their instances.                                            |
| Delete manual instances        | DELETE | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/{alert\_id}/instances | Delete specific instances of a manual finding alert.                                                |

### Manual Findings Results

Retrieve manually added findings and their alert and instance details, screenshots, and grouped views.

| API                                                  | Method | Endpoint                                                                                               | Description                                                                                                |
| ---------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Retrieve manual findings results                     | GET    | /results/environment/{environment\_id}/{scan\_id}/manual\_findings                                     | Get manual findings at the instance level for a scan, with pagination, filtering, sorting, and search.     |
| Retrieve grouped manual findings results             | GET    | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/group                               | Get the count of manual findings (instance level) for each group, based on the specified group-by columns. |
| Retrieve manual findings alert-level results         | GET    | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/alert\_level                        | Get manual findings grouped by alert, with pagination, filtering, sorting, and search.                     |
| Retrieve grouped manual findings alert-level results | GET    | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/alert\_level/group                  | Get the count of manual findings (alert level) for each group, based on the specified group-by columns.    |
| Retrieve manual alert info                           | GET    | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/alert/{alert\_id}/info              | Get the description and details of a specific manual finding alert.                                        |
| Retrieve manual instance info                        | GET    | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/instance/{instance\_id}/info        | Get the details of a specific manual finding instance.                                                     |
| Retrieve manual instance screenshots                 | GET    | /results/environment/{environment\_id}/{scan\_id}/manual\_findings/instance/{instance\_id}/screenshots | Get the screenshots attached to a specific manual finding instance.                                        |
