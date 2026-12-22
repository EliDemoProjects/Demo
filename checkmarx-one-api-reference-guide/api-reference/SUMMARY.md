# Table of contents

## About Checkmarx One (REST) APIs

* [introduction](README.md)
* [scan workflow](about-checkmarx-one-rest-apis/scan-workflow.md)
* [api endpoints summary](about-checkmarx-one-rest-apis/api-endpoints-summary.md)
* [using sca apis](about-checkmarx-one-rest-apis/using-sca-apis.md)
* [authentication](about-checkmarx-one-rest-apis/authentication.md)
* [api parity between checkmarx one and legacy](about-checkmarx-one-rest-apis/api-parity-between-checkmarx-one-and-legacy.md)
* [try it out in swagger](about-checkmarx-one-rest-apis/try-it-out-in-swagger.md)
* [api changelog](about-checkmarx-one-rest-apis/api-changelog/README.md)
  * [api documentation alignment](about-checkmarx-one-rest-apis/api-changelog/api-documentation-alignment.md)

## REST API Reference Guide

* [Assignments](rest-api-reference-guide/assignments.md)
* [DELETE - Delete an Assignment](rest-api-reference-guide/assignments.md#delete)
* [Access Management (PHASE 1)](rest-api-reference-guide/access-management-phase-1/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: false
      downloadLink: false
      grouping: by-operation
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: access-management-phase-1
    ```
* [AI Agents Coordinator](rest-api-reference-guide/ai-agents-coordinator/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
      grouping: by-operation
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: ai-agents-coordinator
    ```
* [AI Triage](rest-api-reference-guide/ai-triage/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
      downloadLink: true
      grouping: by-operation
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: ai-triage
    ```
