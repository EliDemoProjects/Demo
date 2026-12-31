# AI Supply Chain Results

Checkmarx projects can be configured to detect AI supply chain components during scans. AI Supply Chain Security (AISC) analyzes your code and configuration to discover and classify AI-related assets such as models, SDKs, agents, libraries, and MCP components.

Use this API to retrieve AI supply chain results identified in a specific scan for a given project. The results include detected AI asset details returned for that scan, such as asset classification and related metadata available through the API.

> For more information on the types of AI assets detected and how to configure AI Supply Chain Security, see [AI Supply Chain Security](https://docs.checkmarx.com/en/34965-591188-ai-supply-chain-security.html).

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
