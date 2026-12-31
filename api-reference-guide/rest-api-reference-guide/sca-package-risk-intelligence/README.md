# SCA Package Risk Intelligence

The **SCA Package Risk Intelligence API** enables you to retrieve vulnerability and malware risk data for multiple open source packages in a single request.

You can identify packages either by Package URL (**PURL**) or by package name, type, and version, and optionally control the level of detail returned—from high-level risk scores to detailed vulnerability information and remediation guidance.

This API also includes a dedicated endpoint for retrieving package upgrade recommendations from the Checkmarx risk intelligence database.

This provides a Checkmarx-native alternative to third-party vulnerability intelligence services, simplifying integrations with tools such as SBOM management platforms. Each request supports up to **100** packages.

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
