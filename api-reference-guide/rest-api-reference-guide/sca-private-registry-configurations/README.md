# SCA Private Registry Configurations

This API set enables you to manage how Checkmarx One connects to your private repositories: you can create **configurations**, create **configuration tags**, and associate or disassociate configurations with Checkmarx One Projects or with configuration tags.

### Understanding Projects, Configurations, and Tags

Each **configuration** enables Checkmarx One to access packages in a private repo. Configuration details differ depending on the package-manager used to access the package (e.g. .npmrc, settings.xml, NuGet.Config). When using the API, projects do not store credentials directly — instead, a project is linked to one or more configurations. In addition, configurations can be labeled with **tags**. Tags are simply a way to group configurations.

> Before creating configurations, you need to integrate Checkmarx One with your private registry. To learn more, see our documentation [here](https://docs.checkmarx.com/en/34965-365191-private-registry-integration-for-sca-scanner.html).

### Limitations

Currently, this feature is only supported for **JFrog Artifactory** integrations.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

## Workflow

1. In the Checkmarx One web application (UI), [**set up a private registry integration**](https://docs.checkmarx.com/en/34965-365191-jfrog-artifactory-integration-for-sca-scanner.html#id480670). Record the account name you assign — it will be required in the next step.
2. Use `POST /configurations`, to create a configuration. Submit the `content` item, replacing `<MASK_NAME>` with your account name from the last step. Take note of the **configid** returned in the response.
3. Use `POST /projects/configuration/{configId}`, submitting the **configid** retrieved in the last step, to associate Checkmarx One projects with the configuration.

## Private Registries Configuration API — Endpoints Summary

| **API**                                                     | **Method** | **Endpoint**                          | **Description**                                                                                                               |
| ----------------------------------------------------------- | ---------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Configuration**                                           |            |                                       |                                                                                                                               |
| Retrieve all configurations                                 | GET        | `/configurations`                     | This API returns a list of all private registry configurations associated with your tenant account.                           |
| Create a configuration                                      | POST       | `/configurations`                     | Use this API to create a configuration for accessing a private repo.                                                          |
| Retrieve a configuration                                    | GET        | `/configurations/{configId}`          | This API returns a specific configuration, identified by **configId**.                                                        |
| Delete a configuration                                      | DELETE     | `/configurations/{configId}`          | Use this API to delete a specific configuration, identified by **configId.**                                                  |
| Modify a configuration                                      | PATCH      | `/configurations/{configId}`          | Use this API to modify the name and content of a particular configuration.                                                    |
| Retrieve a project's configurations                         | GET        | `/configurations/project/{projectId}` | Use this API to retrieve all configurations associated with a particular Checkmarx project.                                   |
| Associate configurations with a project                     | POST       | `/configurations/project/{projectId}` | Use this API to associate one or more of your existing private repository configurations with a particular Checkmarx project. |
| Disassociate configuration(s) from a project                | DELETE     | `/configurations/project/{projectId}` | Use this API to disassociate **all** private repo configurations from a particular Checkmarx project.                         |
| Retrieve configurations with a specific tag                 | GET        | `/configurations/tag/{tagId}`         | Submit a `tagid` to retrieve a list of configurations associated with that tag.                                               |
| Associate configurations with a tag                         | POST       | `/configurations/tag/{tagId}`         | Use this API to associate one or more of your existing private repository configurations with a particular tag.               |
| Disassociate configuration(s) from a tag                    | DELETE     | `/configurations/tag/{tagId}`         | Use this API to disassociate **all** private repo configurations from a particular tag.                                       |
| **Project**                                                 |            |                                       |                                                                                                                               |
| Retrieve a list of configurations by project                | GET        | `/projects`                           | Use this API to retrieve a list of Checkmarx projects with their associated private registries configurations.                |
| Retrieve a list of projects associated with a configuration | GET        | `/projects/configuration/{configId}`  | Submit a `configid` to retrieve a list of Checkmarx projects associated with that particular configuration.                   |
| Disassociate all projects from a configuration              | DELETE     | `/projects/configuration/{configId}`  | Use this API to disassociate all Checkmarx projects from a particular configuration.                                          |
| Associate project(s) with a configuration                   | POST       | `/projects/configuration/{configId}`  | Use this API to associate one or more Checkmarx projects with a particular private repository configuration.                  |
| **Tag**                                                     |            |                                       |                                                                                                                               |
| Retrieve a list of configurations by tag                    | GET        | `/tags`                               | Use this API to retrieve a list of tags with their associated private registries configurations.                              |
| Create a configuration tag                                  | POST       | `/tags`                               | Use this API to create a new tag.                                                                                             |
| Retrieve a tag's details                                    | GET        | `/tags/{tagId}`                       | Use this API to retrieve a particular tag with its details.                                                                   |
| Modify tag name                                             | PATCH      | `/tags/{tagId}`                       | Use this API to change the name of an existing tag.                                                                           |
| Delete a tag                                                | DELETE     | `/tags/{tagId}`                       | Use this API to delete a particular tag.                                                                                      |
| Retrieve tags of a configuration                            | GET        | `/tags/configuration/{configId}`      | Use this API to retrieve a list of all tags associated with a particular configuration.                                       |
| Associate tag(s) with a configuration                       | POST       | `/tags/configuration/{configId}`      | Use this API to associate one or more tags with a particular private repository configuration.                                |
| Disassociate all tags from a configuration                  | DELETE     | `/tags/configuration/{configId}`      | Use this API to disassociate all tags from a particular configuration.                                                        |
