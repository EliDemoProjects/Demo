# Audit Trail   NEW

## Introduction

> This API replaces the GET /audit API which had previously been used for retrieving log events. Use this API to get a log of events that occurred in your account. Events are recorded for a wide range of events that occur in your Checkmarx One account, including: core platform events, IAM (user management), back office as well as Checkmarx One scanners (currently supported for SCA, Container Security, DAST and BYOR) Event info is stored in [CloudEvents](https://github.com/cloudevents/spec/blob/v1.0.1/spec.md#example) format.

### List of Logged Events

The following list shows the events logged by this service, organized by event category. Each category is displayed as a collapsible section containing the associated events.

<details>

<summary>Scans</summary>

| `event Type`           |
| ---------------------- |
| scans.create           |
| scans.trigger          |
| scans.delete           |
| scan-schedulers.create |
| scan-schedulers.update |
| scan-schedulers.delete |

</details>

<details>

<summary>Applications &#x26; Projects</summary>

| `event Type`             |
| ------------------------ |
| projects.create          |
| projects.update          |
| projects.delete          |
| applications.create      |
| applications.update      |
| applications.delete      |
| applications.associate   |
| applications.unassociate |

</details>

<details>

<summary>Configuration</summary>

| `event Type`                |
| --------------------------- |
| tenant-settings.update      |
| tenant-settings.delete      |
| project-settings.update     |
| project-settings.delete     |
| sast-default-configs.create |
| sast-default-configs.update |
| sast-default-configs.delete |

</details>

<details>

<summary>Webhook</summary>

| `event Type`            |
| ----------------------- |
| tenant-webhooks.create  |
| tenant-webhooks.update  |
| tenant-webhooks.delete  |
| project-webhooks.create |
| project-webhooks.update |
| project-webhooks.delete |

</details>

<details>

<summary>Contributors</summary>

| `event Type`                     |
| -------------------------------- |
| contributing-developers.download |

</details>

<details>

<summary>Data Retention</summary>

| `event Type`          |
| --------------------- |
| data-retention.update |
| data-retention.unlock |

</details>

<details>

<summary>Reports</summary>

| `event Type`   |
| -------------- |
| report.request |

</details>

<details>

<summary>Repostore</summary>

| `event Type`         |
| -------------------- |
| source-code.download |

</details>

<details>

<summary>SCA</summary>

| `event Type`       |
| ------------------ |
| sca-results.update |

</details>

<details>

<summary>API Security</summary>

| `event Type`          |
| --------------------- |
| apisec-results.update |

</details>

<details>

<summary>SAST</summary>

| `event Type`       |
| ------------------ |
| sast-result.update |

</details>

<details>

<summary>Containers</summary>

| `event Type`                   |
| ------------------------------ |
| vulnerability.score-changed    |
| vulnerability.state-changed    |
| vulnerability.severity-changed |
| vulnerability.comment-added    |
| vulnerability.comment-edited   |
| package.muted                  |
| package.snoozed                |
| image.muted                    |
| image.snoozed                  |

</details>

<details>

<summary>Support Tickets</summary>

| `event Type` |
| ------------ |
| ticket.open  |

</details>

<details>

<summary>Ordering Service</summary>

| `event Type`           |
| ---------------------- |
| onboarding-ticket.open |

</details>

<details>

<summary>AM</summary>

| `event Type`      |
| ----------------- |
| assignment.create |
| assignment.delete |

</details>

<details>

<summary>CX IAM</summary>

| `event Type`             |
| ------------------------ |
| users.login              |
| users.logout             |
| users.create             |
| users.update             |
| users.delete             |
| users.unlock             |
| users.assign             |
| users.unassign           |
| role.assign              |
| role.unassign            |
| role.update              |
| role.delete              |
| role.create              |
| groups.create            |
| groups.update            |
| groups.delete            |
| groups.assign            |
| groups.unassign          |
| identity-provider.create |
| identity-provider.update |
| identity-provider.delete |
| oauth2-client.create     |
| oauth2-client.update     |
| oauth2-client.delete     |
| mfa.update               |
| mfa.delete               |
| ldap.create              |
| ldap.update              |
| ldap.delete              |
| eula.accept              |
| eula.decline             |
| realm.update             |

</details>

<details>

<summary>DAST</summary>

| `event Type`            |
| ----------------------- |
| dast-environment.create |
| dast-environment.update |
| dast-environment.delete |
| dast-scans.create       |
| dast-scans.trigger      |
| dast-scans.delete       |

</details>

<details>

<summary>Backoffice</summary>

| `event Type`               |
| -------------------------- |
| backoffice-tenants.create  |
| backoffice-tenants.update  |
| backoffice-tenants.delete  |
| backoffice-tenants.disable |
| backoffice-tenants.enable  |
| backoffice-users.create    |
| backoffice-users.delete    |

</details>

<details>

<summary>BYOR</summary>

| `event Type`        |
| ------------------- |
| byor.create         |
| byor.delete         |
| byor-results.update |

</details>

<details>

<summary>Link</summary>

| `event Type` |
| ------------ |
| link.create  |
| link.update  |
| link.delete  |

</details>

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

{% hint style="info" %}
The access token must be generated by a user who has **Tenant Level** authorization
{% endhint %}
