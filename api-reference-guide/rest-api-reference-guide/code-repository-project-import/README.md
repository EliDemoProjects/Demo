# Code Repository Project Import

Checkmarx One enables you to create code repository import projects in Checkmarx. This is done by setting up an integration with your SCM and creating a Checkmarx One project for each repo that you would like to scan. A code repository import project differs from a manual project in the following ways:

* Webhooks are created for the repository.
* Scans are triggered by push events and pull requests, initiated from the repository itself.
* The entire scanning process is automated. For detailed information about required permissions, see [Code Repository Integrations](https://checkmarx.com/resource/documents/en/34965-68677-code-repository-integrations.html).

### Limitations

* This API is currently supported only for GitHub repos (either via the standard OAuth integration or via GitHub Apps). For other SCMs, you can create manual projects and then use the Project Conversion API to convert them into code repository projects.
* For integrations via GitHub Apps using the Cloud Hosted flow, you must first configure the initial integration with each organization [via the UI](https://docs.checkmarx.com/en/34965-466709-code-repository-integration-using-github-app.html) before importing repositoies via this API.
* There is a maximum of three branches that can be "protected" (scanned) for each project.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
