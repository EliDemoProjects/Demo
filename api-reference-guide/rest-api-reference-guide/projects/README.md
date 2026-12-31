# Projects

A Project in Checkmarx One is a logical entity that represents a source repository, such as a component, microservice, etc. which you intend to scan for vulnerabilities. Each time that you run a scan on the source repository you do so under the same project, enabling you to track vulnerabilities in Checkmarx One throughout your SDLC. When you create a project, you configure the project settings, including specifying Groups for access control.

> When scanning from a zip archive, you must first create a project in your account before you can run the scan. When scanning from a Git repository, there is an option of running a scan without a preconfigured project. In this case, a project is automatically generated and it is given the name of the repo.

Projects can be assigned to applications, together with other related projects. This enables you to view aggregated data for all of the related projects. To add or remove a project's direct (manual) associations with existing applications, use `POST /api/projects/{id}/applications` and `DELETE /api/projects/{id}/applications`.

You can perform all CRUD actions on projects via API.

> Once you have created a project you can run a scan of that project using the Scan APIs.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

### Permissions

To execute calls against the Projects API, the user or OAuth client associated with the access token must have the appropriate Access Management (AM) permissions.

Permissions in Checkmarx One can be assigned at the **Tenant** (global) level or scoped to specific **Projects**:

* **Tenant-level permission:** Required to list all projects or create new projects (e.g., `create-project`, `view-projects`).
* **Project-level permission:** Required to view, edit, or delete a specific project (e.g., `update-project`, `delete-project`).

> **Tip:** Predefined roles such as **`ast-admin`** (full access) and **`ast-scanner`** (create, view, and update projects/scans) include most project permissions out of the box. If you are creating custom roles or dedicated API service clients, assign the granular permissions listed below.

### Pagination

GET `projects`, `last-scan` and `branches` use pagination. By default they return the first 20 results. Use `limit` to adjust the maximum number of results to return and `offset` to specify the number of results to skip before starting to return results. You can use `offset=0` and `limit=0` to get all results.

## Projects Endpoints Summary

| API                                   | Method | Endpoint                             | Required Permission                                                | Description                                                                                                                                    |
| ------------------------------------- | ------ | ------------------------------------ | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Create a project                      | POST   | /projects                            | `create-project` _(Tenant)_                                        | Create a new Checkmarx One project.                                                                                                            |
| Get list of projects                  | GET    | /projects                            | `view-projects` _(Tenant)_                                         | Get a list of all projects in your account.                                                                                                    |
| Get list of tags                      | GET    | /projects/tags                       | `view-projects` _(Tenant)_                                         | Get a list of all tags that have been applied to projects in your account. Tags can be simple strings or key:value pairs.                      |
| Get last scan list                    | GET    | /projects/last-scan                  | `view-projects`, `view-scans` _(Tenant)_                           | Get a list of the most recent scans of each project (based on applied filters), with the scan IDs mapped out to the corresponding project IDs. |
| Get list of branches                  | GET    | /projects/branches                   | `view-projects` _(Project)_                                        | Get a list of all branches of a particular project.                                                                                            |
| Get project info                      | GET    | /projects/{project\_id}              | `view-projects` _(Project)_                                        | Get detailed info about a particular project                                                                                                   |
| Update a project                      | PATCH  | /projects/{project\_id}              | `update-project` _(Project)_                                       | Update the configuration of a project.                                                                                                         |
| Update specific project fields        | PUT    | /projects/{project\_id}              | `update-project` _(Project)_                                       | Change or add specific project details                                                                                                         |
| Delete a project                      | DELETE | /projects/{project\_id}              | `delete-project` _(Project)_                                       | Delete a project.                                                                                                                              |
| Associate applications with a project | POST   | /projects/{project\_id}/applications | `update-project` _(Project)_, `update-application` _(Application)_ | Directly (manually) associate applications with a project. Only the submitted applications are added.                                          |
| Remove applications from a project    | DELETE | /projects/{project\_id}/applications | `update-project` _(Project)_, `update-application` _(Application)_ | Remove direct (manual) application associations from a project.                                                                                |
