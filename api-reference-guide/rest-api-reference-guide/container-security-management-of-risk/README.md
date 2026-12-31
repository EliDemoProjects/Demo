# Container Security   Management of Risk

This API enables you to triage results and view triage logs for the Container Security scanner. There are two ways by which you can triage Container Security results:

* **Management of Risks** - change the _state_ and/or _severity_ of a specific risk. For a complete explanation of this process, see our documentation [here](https://docs.checkmarx.com/en/34965-68516-managing--triaging--vulnerabilities.html)
* **Management of Images/Packages** - change the _status_ of an image or package. For a complete explanation of this process, see our documentation [here](https://docs.checkmarx.com/en/34965-338762-triaging-container-security-results.html#UUID-8ce0839b-6777-7457-3ce1-c7144be15cb2_section-idm234918088895051)

## Workflow for Triaging Packages and Vulnerabilities

In order to use the `Update package status` API or the `Update vulnerability status` API, you will need to submit `packageID` of the package that you would like to update.

The `packageId` is constructed from the charecteristics of the package, as follows:

```txt
packageId = type + '#-#' + packageName + '#-#' + packageVersion + '#-#' + distribution
```

**Example**

For a package with the following characteristics:

| field          | value   |
| -------------- | ------- |
| type           | npm     |
| packageName    | lodash  |
| packageVersion | 4.17.21 |
| distribution   | deb     |

Construct the `packageId` string as follows: `npm#-#lodash#-#4.17.21#-#deb`

The package characteristics can be determined from data gathered using the [Container Security GraphQL APIs](https://docs.checkmarx.com/en/34965-397992-container-security-graphql-api-documentation.html).

When you identify a package or vulnerability that you want to triage, query GraphQL for these 4 package fields:

```graphql
items {
  type
  packageName
  packageVersion
  distribution
}
```

Then, use this data to construct the `packageId`, as described above.

## Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
