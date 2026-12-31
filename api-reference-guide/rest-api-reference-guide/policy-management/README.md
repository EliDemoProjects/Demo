# Policy Management

Policy management enables you to apply customized security rules to your Checkmarx One Projects. Policies are applied to specific projects. Whenever a project is scanned, Checkmarx One checks for policy violations.

> For more information about Policies, see [Policy Management Overview](https://docs.checkmarx.com/en/34965-135219-policy-management-overview.html#UUID-3a013b60-2c57-c933-bb2a-3f46f116f5c5) in our documentation portal.

Use this API to retrieve results for the policies that apply to the specified scan of a project. You can also use this API to assign or unassign projects from a specific policy.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
