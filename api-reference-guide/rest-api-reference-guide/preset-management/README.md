# Preset Management

{% hint style="warning" %}
This API replaces [`api/presets`](https://ast-master-components.dev.cxast.net/spec/v1?urls.primaryName=Sast%20Queries%20Audit%20Presets), which has been deprecated.
{% endhint %}

\## Overview The Preset Management API provides access to create, read, clone, and manage scan presets.

A **preset** is a saved selection of Checkmarx queries drawn from one or more query families (e.g., `ASP`, `Apex`, `CSharp`).

Checkmarx provides a set of predefined presets. These are **read-only** and cannot be modified or deleted. For a full list of our predefined presets, see [here](https://docs.checkmarx.com/en/34965-46451-preset-manager.html#UUID-908030b4-451f-2b8e-b2a9-e2fdcb924ed7_UUID-50d4b459-845f-ca17-3dde-99ea2bb664f1).

The bulk of the Preset Management API is devoted to custom presets, which can be created, edited, and managed programmatically. Custom presets allow users to define and maintain their own query groups to tailor scan behavior.

> This API deals with managing presets themselves. It does not cover configuring which presets are utilized in your scans. To configure which presets are run in which scans, use our Scan Configuration Service API

### Authentication

Authentication for all Checkmarx One endpoints is done using JWT (JSON Web Token) access token. Access tokens are generated using the Authentication API.

> To implement this API, you must have the following roles/permissions: `view-preset`,`delete-preset`,`create-preset`,`update-preset`

### Limitations

Currently, presets are supported **only** for SAST and IAC scanners.

## Workflow

#### Create a new preset

* **Create a new preset from scratch**
  1. Use `POST /api/preset-manager/{scanner}/presets` to create a new preset from scratch. A unique preset Id is returned. **OR**
* **Create a new preset by cloning**
  1. Use `GET /api/preset-manager/{scanner}/presets` to retrieve a list of available presets for your account.
  2. Clone and rename a particular preset by submitting its preset id, using `POST /api/preset-manager/{scanner}/presets/{id}/clone`. The API returns a unique id for the cloned preset. You now have a new editable preset with a unique name and ID.

#### Add a query to the new preset

1. Use `GET /api/preset-manager/{scanner}/presets/{id}`, indicating the preset id (returned in step 2 of **Create a new preset by cloning**), to retrieve a detailed list of the queries currently included in the new preset.
2. Use `GET /api/preset-manager/{scanner}/query-families` to retrieve a list of available query families.
3. Use `GET /api/preset-manager/{scanner}/query-families/{query-family}/queries` to retrieve a list of queries included in a given family.
4. Use `PUT /api/preset-manager/{scanner}/presets/{id}` to update your preset with new queries from the list retrieved in step 3. You now have a functional custom preset.

## Preset Management Endpoints Summary

| API                                  | Method | Endpoint                                           | Description                           |
| ------------------------------------ | ------ | -------------------------------------------------- | ------------------------------------- |
| **Presets**                          |        |                                                    |                                       |
| Retrieve list of presets             | GET    | `/{scanner}/presets`                               | Retrieve list of presets.             |
| Create a new preset                  | POST   | `/{scanner}/presets`                               | Create a new preset.                  |
| Retrieve specific preset details     | GET    | `/{scanner}/presets/{id}`                          | Retrieve specific preset details.     |
| Update a preset by ID                | PUT    | `/{scanner}/presets/{id}`                          | Update a preset by ID.                |
| Delete a preset by ID                | DELETE | `/{scanner}/presets/{id}`                          | Delete a preset by ID.                |
| Clone a preset                       | POST   | `/{scanner}/presets/{id}/clone`                    | Clone a preset.                       |
| **Queries**                          |        |                                                    |                                       |
| Retrieve list of query families      | GET    | `/{scanner}/query-families`                        | Retrieve list of query families.      |
| Retrieve list of queries in a family | GET    | `/{scanner}/query-families/{query-family}/queries` | Retrieve list of queries in a family. |
