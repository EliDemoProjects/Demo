# Uploads

{% hint style="warning" %}
**Note:** The `POST /api/uploads` endpoint is part of the Checkmarx One API itself. The `PUT` operation uses a **pre-signed upload URL** that is returned from the `POST /api/uploads` call, and does **not** use the `{Base_URL}/api/uploads` path.
{% endhint %}

## Overview

Use this API to upload a zip archive to a preconfigured storage location. You will then be able to run a scan on the source code contained in the zip archive.

> If you are scanning the source code directly from a Git repo, then this procedure is not needed. Use `POST /api/scans` to run a scan on the source code in the repo.

### Workflow

1. Use `POST api/uploads` to generate an upload link.
2. Use `PUT {UploadLink}`, specifying the upload link and specifying the upload link and the binary contents of the ZIP file in the request body, to upload your file.
3. Use `POST /api/scans`, specifying the `projectId` and upload link, to scan the ZIP file.
4. Use `GET /api/scans/{id}` to check the status of the scan.
5. View the results using `GET /api/results`, specifying the `scanId`. Alternatively, you can view the results in the Checkmarx One web portal (UI), see [Scan Results](https://checkmarx.com/resource/documents/en/34965-19127-viewing-the-scan-results-page.html).

### Uploading large files (multipart upload)

For large files, you can upload the ZIP archive in multiple parts:

1. Use `POST /start-multipart-upload` to start the upload. The response returns the `UploadID` and the `objectName`, which you use in the following steps.
2. For each part, use `POST /multipart-presigned`, specifying the `uploadID` and `objectName` (returned in step 1) and the `partNumber`, to get a pre-signed URL (`presignedURL`). Then upload the part to the returned URL using `PUT`.
3. Use `POST /complete-multipart-upload`, specifying the `uploadID` and `objectName` (returned in step 1) and the list of parts (`partNumber` and `eTag`), to complete the upload.
4. To cancel an upload, use `POST /abort-multipart-upload`, specifying the `uploadID` and `objectName` (returned in step 1).

### Uploads Endpoints Summary

The following is a list of Checkmarx One APIs that relate to uploads:

| API                       | Method | Endpoint / Target                        | Description                                                                                                                              |
| ------------------------- | ------ | ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Generate upload link      | POST   | `/api/uploads`                           | Returns a **pre-signed upload URL** used in the next step and in `POST /api/scans`.                                                      |
| {uploadLink}              | PUT    | **pre-signed URL (full URL)**            | Upload the ZIP **directly to the full URL** returned by `POST /api/uploads`. Do **not** prepend a base URL.                              |
| Start multipart upload    | POST   | `/api/uploads/start-multipart-upload`    | Starts a multipart upload and returns the upload ID and object name.                                                                     |
| Get part pre-signed URL   | POST   | `/api/uploads/multipart-presigned`       | Returns a pre-signed URL for uploading one part. Requires the upload ID and object name returned by Start multipart upload.              |
| Complete multipart upload | POST   | `/api/uploads/complete-multipart-upload` | Completes a multipart upload from the list of uploaded parts. Requires the upload ID and object name returned by Start multipart upload. |
| Abort multipart upload    | POST   | `/api/uploads/abort-multipart-upload`    | Aborts a multipart upload. Requires the upload ID and object name returned by Start multipart upload.                                    |
