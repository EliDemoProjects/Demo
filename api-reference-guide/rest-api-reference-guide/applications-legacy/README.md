# Applications (legacy)

{% hint style="warning" %}
**Legacy API.** This documentation applies to tenants that do **not** have Direct Association (DA) enabled. If your tenant has DA enabled, the `/applications/{id}/project-rules` endpoints are not available. See the Applications (Direct Association with Rules) documentation instead, which describes the `/applications/{id}/rules` endpoints and association of projects using both `projectIds` and `rules`. The rules endpoints documented here are deprecated and they will be replaced by different endpoints when you migrate to DA.
{% endhint %}

## Overview

An **Application** in Checkmarx One is a logical entity that represents a group of related Projects. Grouping Projects together in an Application enables you to view aggregated data for all of the related Projects. You can perform all CRUD actions on Applications and Application “rules” via API.

{% hint style="info" %}
Scanning is done on the project level. Applications are only relevant for viewing scan results.
{% endhint %}

**Application "Rules"**

The Application configuration includes defining “rules” that determine which Projects are associated with that Application. For example, you can assign all Projects that either have the tag “demo” or have “demo” as part of their name to a particular Application.

Projects are not required to be assigned to an Application.

{% hint style="info" %}
You can create rules within the `POST /api/applications` call. It is not necessary to create rules separately using the Application rule APIs.
{% endhint %}

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

## Applications Endpoints Summary

| API                                 | Method | Endpoint                                                 | Description                                                                                                                   |
| ----------------------------------- | ------ | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Applications**                    |        |                                                          |                                                                                                                               |
| Create an application               | POST   | /applications                                            | Create a new Checkmarx One application, which is used for organizing projects.                                                |
| Get list of applications            | GET    | /applications                                            | Get a list of all applications in your account.                                                                               |
| Get list of application tags        | GET    | /applications/tags                                       | Get a list of all tags that have been applied to applications in your account. Tags can be simple strings or key:value pairs. |
| Get application info                | GET    | /applications/{application\_id}                          | Get detailed info about a particular application.                                                                             |
| Update an application               | PUT    | /applications/{application\_id}                          | Edit the entire configuration of an application                                                                               |
| Update specific application fields  | PATCH  | /applications/{application\_id}                          | Change or add specific application details                                                                                    |
| Delete an application               | DELETE | /applications/{application\_id}                          | Delete an application                                                                                                         |
| **Applications Rules - Deprecated** |        |                                                          |                                                                                                                               |
| Create an application rule          | POST   | /applications/{application\_id}/project-rules            | Create a new rule for a particular application.                                                                               |
| Get list of application rules       | GET    | /applications/{application\_id}/project-rules            | Get a list of all rules for a particular application.                                                                         |
| Get info about an application rule  | GET    | /applications/{application\_id}/project-rules/{rule\_id} | Get info about a particular application rule.                                                                                 |
| Update an application rule          | PUT    | /applications/{application\_id}/project-rules/{rule\_id} | Update the configuration of an application rule.                                                                              |
| Delete an application rule          | DELETE | /applications/{application\_id}/project-rules/{rule\_id} | Delete an application rule.                                                                                                   |
