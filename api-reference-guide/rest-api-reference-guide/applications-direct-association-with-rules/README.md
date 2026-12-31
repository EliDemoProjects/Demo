# Applications (Direct Association   with Rules)

An **Application** in Checkmarx One is a logical entity that represents a group of related Projects. Grouping Projects together in an Application enables you to view aggregated data for all of the related Projects. You can perform all CRUD actions on Applications and Application "rules" via API.

> Scanning is done on the project level. Applications are only relevant for viewing scan results.

### Direct Association (DA) with Rules

The behavior described in this document relates to the current phase of **Direct Association (DA)** which includes the option to associate projects directly by specifying `projectIds`, or based on `rules`. Tenants that do not have DA enabled continue to use the legacy application functionality, which is documented separately - see Legacy API.

### Associating projects with an application

Projects can be associated with an Application in two ways. The **Association type** column in the Checkmarx One UI shows which one applies to each project:

* **Manual** - the project is associated directly, using its project ID (`projectIds`), or using its full project name with a `project.name.in` rule.
* **Rules** - the project is associated automatically because it matches an application rule.

The maximum number of projects that can be associated with a given application is 5000 (manual and rule-based).

**Application "Rules"**

The Application configuration can include "rules" that determine which Projects are automatically associated with that Application. For example, you can assign all Projects that either have the tag "demo" or have "demo" as part of their name to a particular Application name. For multiple rules, an **OR** operator is used, so a project that matches any one of the rules is associated with the Application.

Supported rule types: `project.name.starts-with`, `project.name.in`, `project.name.contains`, `project.name.regex`, `project.tag.key.exists`, `project.tag.value.exists`, `project.tag.key-value.exists`.

Max 200 rules per application.

Projects are not required to be assigned to an Application.

> You can create rules and/or associate projects directly within the `POST /api/applications` call, using the `rules` and `projectIds` parameters. Both can be submitted together. It is not necessary to create rules separately using the Application rule APIs.

> To add or remove direct (manual) project associations for an existing application without re-submitting the whole application, use `POST /api/applications/{id}/projects` and `DELETE /api/applications/{id}/projects`. Unlike `PUT /api/applications/{id}`, which replaces the existing manual associations when `projectIds` is submitted, `POST` adds only the submitted projects.

{% hint style="warning" %}
For tenants with DA enabled, the legacy `/applications/{id}/project-rules` endpoints are not available. Use the `/applications/{id}/rules` endpoints documented below.
{% endhint %}

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

## Applications Endpoints Summary

| API                                    | Method | Endpoint                                         | Description                                                                                                                                  |
| -------------------------------------- | ------ | ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Applications**                       |        |                                                  |                                                                                                                                              |
| Create an application                  | POST   | /applications                                    | Create a new Checkmarx One application, which is used for organizing projects. Projects can be associated using `projectIds` and/or `rules`. |
| Get list of applications               | GET    | /applications                                    | Get a list of all applications in your account.                                                                                              |
| Get list of application tags           | GET    | /applications/tags                               | Get a list of all tags that have been applied to applications in your account. Tags can be simple strings or key:value pairs.                |
| Get application info                   | GET    | /applications/{application\_id}                  | Get detailed info about a particular application.                                                                                            |
| Update an application                  | PUT    | /applications/{application\_id}                  | Edit the entire configuration of an application                                                                                              |
| Update specific application fields     | PATCH  | /applications/{application\_id}                  | Change or add specific application details                                                                                                   |
| Delete an application                  | DELETE | /applications/{application\_id}                  | Delete an application                                                                                                                        |
| Associate projects with an application | POST   | /applications/{application\_id}/projects         | Directly (manually) associate projects with an application. Only the submitted projects are added.                                           |
| Remove projects from an application    | DELETE | /applications/{application\_id}/projects         | Remove direct (manual) project associations from an application.                                                                             |
| **Applications Rules**                 |        |                                                  |                                                                                                                                              |
| Create an application rule             | POST   | /applications/{application\_id}/rules            | Create a new rule for a particular application. Matching projects are associated automatically.                                              |
| Get list of application rules          | GET    | /applications/{application\_id}/rules            | Get a list of all rules for a particular application.                                                                                        |
| Update an application rule             | PUT    | /applications/{application\_id}/rules/{rule\_id} | Update the configuration of an application rule. Matching projects are recalculated.                                                         |
| Delete an application rule             | DELETE | /applications/{application\_id}/rules/{rule\_id} | Delete an application rule and remove the project associations it created.                                                                   |
