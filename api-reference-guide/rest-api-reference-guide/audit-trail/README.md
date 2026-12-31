# Audit Trail

## Audit Trail

## Audit Trail API

### Introduction

{% hint style="warning" %}
This API has been deprecated. Log events are now available via GET /audit-events.
{% endhint %}

Use this API to get a log of events that occurred in your account. Events are recorded for user management activities such as creation or deletion of users and roles. In addition, events are recorded for several other Checkmarx One services.

> Event info is stored in [CloudEvents](https://github.com/cloudevents/spec/blob/v1.0.1/spec.md#example) format.

Events for the current day are given as a JSON object with a record for each event. Events from previous dates are returned as links to downloadable JSON files

> By _default_, events are returned for the previous 365 days. You can filter the response by date using the `from` and `to` query parameters.

#### List of Logged Events

The following list shows the events that are currently logged by this service.

<details>

<summary>cx-iam events (user management)</summary>

* events.cxiam.user.account.login
* events.cxiam.user.account.deleted
* events.cxiam.user.account.created
* events.cxiam.user.account.updated
* events.cxiam.user.account.unlocked
* events.cxiam.user.email.verifie
* events.cxiam.user.password.reset
* events.cxiam.user.iam-role.assigned
* events.cxiam.user.iam-role.unassigne
* events.cxiam.user.iam-role.created
* events.cxiam.user.iam-role.deleted
* events.cxiam.user.ast-role.created
* events.cxiam.user.ast-role.updated
* events.cxiam.user.ast-role.deleted
* events.cxiam.user.cb-role.created
* events.cxiam.user.cb-role.updated
* events.cxiam.user.cb-role.deleted
* events.cxiam.user.ast-role.assigned
* events.cxiam.user.ast-role.unassigned
* events.cxiam.role.ast-role.assigned
* events.cxiam.role.ast-role.unassigned
* events.cxiam.user.cb-role.assigned
* events.cxiam.user.cb-role.unassigned
* events.cxiam.role.iam-role.assigned
* events.cxiam.role.iam-role.unassigned
* events.cxiam.role.cb-role.assigned
* events.cxiam.role.cb-role.unassigned
* events.cxiam.user-group.account.deleted
* events.cxiam.user-group.account.created
* events.cxiam.user-group.account.updated
* events.cxiam.user-group.ast-role.assigne
* events.cxiam.user-group.ast-role.unassigned
* events.cxiam.user-group.cb-role.assigne
* events.cxiam.user-group.cb-role.unassigne
* events.cxiam.user-group.iam-role.unassigned
* events.cxiam.user-group.iam-role.assigned
* events.cxiam.user-group.managers.unassigne
* events.cxiam.user-group.managers.assigned
* events.cxiam.user-group.user.assigned
* events.cxiam.user-group.user.unassigne
* event.cxiam.identity-provider.deleted
* events.cxiam.identity-provider.created
* events.cxiam.identity-provider.updated
* events.cxiam.oauth2-client.created
* events.cxiam.oauth2-client.update
* events.cxiam.oauth2-client.deleted
* events.cxiam.oauth2-client.ast-role.unassigned
* events.cxiam.oauth2-client.iam-role.unassigned
* events.cxiam.user.mfa.deleted
* events.cxiam.user.mfa.updated
* events.cxiam.ldap.created
* events.cxiam.ldap.updated
* events.cxiam.ldap.deleted
* events.cxiam.eula.accepted
* events.cxiam.eula.declined
* events.cxiam.realm.updated

</details>

<details>

<summary>Other Checkmarx One services</summary>

* events.ast-reports.report.requested
* events.configuration.defaultConfig.create
* events.configuration.defaultConfig.delete
* events.configuration.defaultConfig.update
* events.support-tickets.ticket.open

</details>

#### Workflow

* Use `GET /api/audit` to get the events for the current day as well as URL links for events on previous days.
* For each previous day, use `GET \<URL>` to get the events for that day.

> You need to submit your JWT token with each request.

#### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
