# Feedback Apps

The Feedback Apps feature allows Checkmarx One users to integrate with external Bug Tracking and Alerting services.

**Bug Tracking services** include **Jira, GitHub Issue**, and **Azure DevOps Bug Board**. Integration with these supported services enables Checkmarx One users to automate the creation, modification, and closure of tickets.

**Alerting services** include **Slack**, **Microsoft Teams**, and **Email** notification services. The integration with these services serves as a way of alerting other team members about found vulnerabilities by sending a scan summary report to the respective channels. The report includes a results summary which presents the number of detected vulnerabilities in the scanned code. In addition, you can receive alerts when a newly discovered SCA vulnerability is detected in a package that is used in your projects.

### Feedback Profiles

Feedback Profiles are entities in Checkmarx One where users can assign Feedback Apps and Projects. Users have the flexibility to assign either a single Feedback App or multiple Feedback Apps to a specific Feedback Profile. For example, by assigning multiple Feedback Apps to a Feedback Profile, a ticket can be opened in Jira while simultaneously triggering an alert in a Slack channel. Additionally, users can assign the same Feedback App to multiple Feedback Profiles.

> For more information about Feedback Apps and Feedback Profiles, see [documentation](https://docs.checkmarx.com/en/34965-68747-feedback-apps.html).

## Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
