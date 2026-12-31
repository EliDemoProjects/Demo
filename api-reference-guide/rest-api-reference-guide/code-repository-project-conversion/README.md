# Code Repository Project Conversion

Checkmarx One enables you to convert (migrate) existing Checkmarx projects to Code Repository projects. Checkmarx manual projects are used to trigger scans of zip files or code repository paths via the Checkmarx One platform. When migrating a manual project to a Code Repository based project, the following modifications take place:

* Webhooks are created for the organization and repository.
* The scan trigger changes to push events and pull requests, initiated from the repository itself.
* The entire scanning process is automated.

The migrated project retains its scan history, and all pre-configured scan rules remain unchanged.

The migration process is supported for GitHub (via OAuth or GitHub Apps), GitLab, Bitbucket, and Azure DevOps - Cloud-hosted / Self-hosted. For detailed information about required permissions for each SCM, see [Code Repository Integrations](https://checkmarx.com/resource/documents/en/34965-68677-code-repository-integrations.html).

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

## Project Conversion Endpoints Summary

| API                                | Method | Endpoint            | Description                                                         |
| ---------------------------------- | :----: | ------------------- | ------------------------------------------------------------------- |
| Convert a project                  |  POST  | /project-conversion | Migrate (convert) one or more projects to Code Repository projects. |
| Retrieve project conversion status |   GET  | /project-conversion | Retrieve the status of a project conversion process.                |
