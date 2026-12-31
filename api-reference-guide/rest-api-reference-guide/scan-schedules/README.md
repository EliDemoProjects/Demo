# Scan Schedules

## Scan Schedules

## Overview

These APIs are used to create scan schedules, which trigger scans of your Checkmarx One projects based on the specified recurring schedule.

> Calls to the following endpoints can take up to 11 minutes to complete:

* `Retrieve list of scan schedules`
* `Retrieve a scan schedule`
* `Delete a scan scheduled`
* `Create a scan schedule`

### Current Limitations

* The only activities that can be scheduled are scans
* There can only be one project per schedule and one schedule per project (one-to-one)
* Current recurrence options are either once a day or weekly, on one or more specific days of the week
* Currently, only supports triggering the following scanners: sast, sca and kics (IaC Security)
* Maximum 1k schedules allowed per tenant account
* Scheduled scans may be delayed by up to 15 minutes from the specified time, depending on the pending queue1

### Scan Scheduling Endpoints Summary

| API                             | Method | Endpoint | Description                                                                                   |
| ------------------------------- | ------ | -------- | --------------------------------------------------------------------------------------------- |
| **Scan Scheduling**             |        |          |                                                                                               |
| Retrieve list of scan schedules | GET    | /        | Get a list of schedules in your account, including details about the timing of each schedule. |
| Retrieve a scan schedule        | GET    | /{id}    | Get the schedule for a specific project.                                                      |
| Delete a scan scheduled         | DELETE | /{id}    | Delete the scan schedule for the specified project.                                           |
| Create a scan schedule          | POST   | /{id}    | Create a schedule for scanning a project.                                                     |
| Update a scan schedule          | PATCH  | /{id}    | Update the scan schedule for a specific project.                                              |
