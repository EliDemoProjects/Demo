---
cover: ../../.gitbook/assets/checkmarx-one-cover-v2.png
coverY: 0
coverHeight: 112
layout:
  width: default
  cover:
    visible: true
    size: background
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Access Management (PHASE 1)

{% hint style="warning" %}
This section relates to Phase 1 of the new Access Management feature, which is being rolled out gradually for customers. Documentation for Phase 2 will be available soon. Please contact your Checkmarx account agent to verify whether this is supported yet for your account.
{% endhint %}

The Access Management APIs are used for managing access to specific resources in your tenant account. An admin user can use the POST `Create an assignment` API to create an "asignment". An assignment specifies one or more "entities" (user, usergroup or OAuth Client) and grants them permission to access specific "resources" (tenant, application or project). These APIs also enable you to access detailed information about all assignments in your account.

{% hint style="warning" %}
Currently, the set of actions that a user can take on each resource is determined by the permissions that they have across the tenant account. In a later phase, it will be possible to assign granular permissions relative to specific resources.
{% endhint %}

### Access Management (Phase 1) Endpoints Summary

| API                             | Method | Endpoint         | Description                                                           |
| ------------------------------- | ------ | ---------------- | --------------------------------------------------------------------- |
| **Access Management Endpoints** |        |                  |                                                                       |
| Create an assignment            | POST   | `/`              | Create an "assignment" to grant entities permission to resources.     |
| Delete an assignment            | DELETE | `/`              | Delete an assignment and revoke all associated permissions.           |
| Retrieve an assignment          | GET    | `/`              | Get detailed information about a specific assignment.                 |
| Retrieve entities               | GET    | `/entities-for`  | Get info about entities assigned to a resource and their permissions. |
| Check access                    | GET    | `/has-access`    | Check if the current user has permission for an action on a resource. |
| Retrieve accessible resources   | GET    | `/get-resources` | List resources available to the current user.                         |
| **User Management Endpoints**   |        |                  |                                                                       |
| Retrieve groups                 | GET    | `/groups`        | Get a list of user groups in the tenant account.                      |
| Retrieve users                  | GET    | `/users`         | Get info about users in the tenant account.                           |
| Retrieve clients                | GET    | `/clients`       | Get info about OAuth clients in the tenant account.                   |
