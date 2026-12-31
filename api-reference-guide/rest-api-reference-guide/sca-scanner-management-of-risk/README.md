# SCA Scanner   Management of Risk

## SCA Scanner - Management of Risk

## Overview

These APIs enable you to manage risk by triaging specific vulnerability results. You can also manage packages by ignoring vulnerable packages.

### Management of Risk

Checkmarx SCA assigns a profile (predicate) to each risk instance (i.e., vulnerability or Supply Chain (i.e., Suspected Malware) risk), consisting of state, risk score and comments. This enables users to prioritize remediation activity and manage risks throughout the SDLC. You can change the state and risk score for a particular risk instance. A "Risk Instance" is defined as a specific risk that is associated with a particular package. So that, if a particular risk affects several packages that are used in your project, each instance will have its own profile. For each action, you must add a comment explaining the rational behind the action. You also need to specify one or more projects for which the change will take effect.

> A unique risk is identified based on: packageName, packageVersion, packageManager and vulerabilityId (or supplyChainRiskId).

#### Changing the State

Each instance of a risk identified by SCA has a state assigned to it. Possible states are: To Verify, Not Exploitable, Confirmed, Urgent and Proposed Not Exploitable. All new risks are initially marked as To Verify, meaning that the threat from this risk has not yet been verified and needs to be assessed by your appsec team. During the onboarding process (and subsequent result reviews), if you determine that a risk isn't vulnerable to exploitation, e.g., the package isn't used or the source code doesn't call the vulnerable method, then you can mark it as Proposed Not Exploitable or Not Exploitable. If you determine that it does pose a threat, then you can mark it as Confirmed or Urgent.

#### Changing the Risk Score

Checkmarx intially designates the risk score based on the most recent available version of the NVD CVSS (Common Vulnerability Scoring System) for that vulnerability. You can change the Severity for a particular risk instance according to your team's AppSec analysis.

### Management of Packages - Muting/Snoozing Packages

If you determine that a particular package should be used in your project despite the vulnerabilities associated with it, you can mute the package. Vulnerabilities associated with a muted package won't be counted in the risk summary and the vulnerabilities won't be shown in the scan results. There is also an option to mute a package temporarily by marking it as "snooze". When you "snooze" a package, you need to specify the end time until which it will be "snoozed". Once that time passes it will automatically revert back to being "monitored" in subsequent scan results and a new scan will run automatically in order to update the results. For each action, you must add a comment explaining the rational behind the action. You also need to specify the project for which the change will take effect.

> A unique package is identified based on: packageName, packageVersion and packageManager.

### Authentication

Authentication is done using a JWT (JSON Web Token) access token.

### Permissions

For Management of Risk, the following permissions are applicable:

* update-result (can update all result states and severities except Not exploitable state)
* update-result-state-not-exploitable (can change to this state only)
* update-result-state-propose-not-exploitable (can change to this state only)
* update-result-states (can change all states except not-exploitable; can’t change the severity)
* update-result-severity (can change only severities)

> For additional details about triage permissions, see [here](https://docs.checkmarx.com/en/34965-68516-managing--triaging--vulnerabilities.html#UUID-bc2397a3-1614-48bc-ff2f-1bc342071c5a_UUID-1f79bbeb-1491-f6fa-74a6-da4263b3eaa4).

For Management of Packages, the following permissions are applicable:

* update-package-state-mute (can mute packages)
* update-package-state-snooze (can snooze packages)

### SCA Scanner – Management of Risk Endpoints Summary

| API                              | Method | Endpoint                         | Description                                                                                                     |
| -------------------------------- | ------ | -------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Management of Packages**       |        |                                  |                                                                                                                 |
| Update package state             | POST   | /packages                        | Mute a package so that the associated vulnerabilities will be ignored in the scan results.                      |
| Update package state (bulk)      | POST   | /packages/bulk                   | Mute several packages so that the associated vulnerabilities will be ignored in the scan results.               |
| **Management of Risk**           |        |                                  |                                                                                                                 |
| Update supply chain risk         | POST   | /package-supply-chain-risks      | Change the state and risk score for a specific instance of a supply chain (i.e., Suspected Malware) risk.       |
| Update supply chain risks (bulk) | POST   | /package-supply-chain-risks/bulk | Change the state and risk score for several specific instances of supply chain (i.e., Suspected Malware) risks. |
| Update vulnerability             | POST   | /package-vulnerabilities         | Change the state and risk score for a specific instance of a vulnerability.                                     |
| Update vulnerabilities (bulk)    | POST   | /package-vulnerabilities/bulk    | Change the state and risk score for several specific instances of vulnerabilities.                              |
