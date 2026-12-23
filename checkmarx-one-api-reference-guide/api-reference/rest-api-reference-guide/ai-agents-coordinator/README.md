---
cover: ../../.gitbook/assets/checkmarx-one-cover-v2.png
coverY: 0
coverHeight: 121
layout:
  width: default
  cover:
    visible: true
    size: background
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# AI Agents Coordinator

### Overview

The **AI Agents Coordinator API** enables you to retrieve and manage AI Triage and AI Remediation configurations at the account and project levels. You can configure automatic and manual triage and remediation, define which findings are eligible for processing, and control which settings can be overridden at the project level.

The API also enables you to retrieve, filter, and export the execution history of automated triage and remediation actions.

> Currently supported for the **SAST** and **SCA** scanners.

#### Sample Workflow: Configure Automatic AI Triage and Remediation

This workflow demonstrates how to configure automatic AI Triage and Remediation at the account and project levels.

1. **Retrieve account configuration:** Call `GET /configuration` to retrieve the current AI Triage and Remediation settings, including the permissions for project-level overrides.
2. **Configure automatic actions:** Call `PUT /configuration` to enable automatic triage and remediation and define the filters that determine which findings are eligible for processing.
3. **Retrieve project configuration:** Call `GET /projects/{project_id}/configuration` to retrieve the current configuration for a specific project.
4. **Configure project settings (optional):** Call `PUT /projects/{project_id}/configuration` to customize the settings for the project, provided the account configuration permits the relevant overrides.

#### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.
