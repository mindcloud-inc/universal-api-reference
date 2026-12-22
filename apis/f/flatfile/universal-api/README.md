# <img src="https://images.mindcloud.co/apps/icons/flatfile-icon-512_1775826588725.png" alt="Flatfile logo" width="28" height="28"> Flatfile: Universal API

Flatfile API integration for managing environments, spaces, workbooks, sheets, records, files, jobs, users, views, documents, snapshots, and data clips.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flatfile/latest
- **Actions:** 51
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://flatfile.com
- **Vendor API docs:** https://reference.flatfile.com/overview/welcome

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Environments](actions/list-environments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/list-environments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (51)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves the current account from Flatfile. |

### Calculation

| Action | Operation | Description |
| --- | --- | --- |
| [List Calculations](actions/list-calculations.md) | read | Retrieves calculations for a sheet in Flatfile. |

### Cell Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cell Values](actions/get-cell-values.md) | read | Retrieves record cell values by field in Flatfile. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Environment](actions/get-environment.md) | read | Retrieves a specific environment from Flatfile. |
| [List Environments](actions/list-environments.md) | read | Retrieves a list of environments from Flatfile. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Clone File](actions/clone-file.md) | create | Creates a copy of a file in Flatfile. |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Flatfile. |
| [Get File](actions/get-file.md) | read | Retrieves a specific file from Flatfile. |
| [List Files](actions/list-files.md) | read | Retrieves a list of files from Flatfile. |
| [Update File](actions/update-file.md) | update | Updates an existing file in Flatfile. |
| [Upload File](actions/upload-file.md) | create | Uploads a new file to Flatfile. |

### File Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a specific file from Flatfile. |

### Header Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Detect File Header](actions/detect-file-header.md) | create | Detects the header row in a Flatfile file. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Job](actions/acknowledge-job.md) | update | Acknowledges a specific job in Flatfile. |
| [Complete Job](actions/complete-job.md) | update | Completes a specific job in Flatfile. |
| [Create Job](actions/create-job.md) | create | Creates a new job in Flatfile. |
| [Delete Job](actions/delete-job.md) | delete | Deletes an existing job from Flatfile. |
| [Execute Job](actions/execute-job.md) | update | Executes a specific job in Flatfile. |
| [Get Job](actions/get-job.md) | read | Retrieves a specific job from Flatfile. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves a list of jobs from Flatfile. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in Flatfile. |

### Job Execution Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Execution Plan](actions/get-job-execution-plan.md) | read | Retrieves a job execution plan from Flatfile. |

### Publishable Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Publishable Key](actions/get-publishable-key.md) | read | Retrieves a publishable key for a Flatfile environment. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Records](actions/bulk-update-records.md) | update | Bulk updates matching records in a Flatfile sheet. |
| [Delete Records](actions/delete-records.md) | delete | Deletes records from a Flatfile sheet. |
| [Find And Replace Records](actions/find-and-replace-records.md) | update | Finds and replaces matching record values in Flatfile. |
| [Get Records](actions/get-records.md) | read | Retrieves records from a sheet in Flatfile. |
| [Insert Records](actions/insert-records.md) | create | Creates new records in a Flatfile sheet. |
| [Update Records](actions/update-records.md) | update | Updates existing records in a Flatfile sheet. |

### Record Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Record Counts](actions/get-record-counts.md) | read | Retrieves record counts for a Flatfile sheet. |

### Record Index

| Action | Operation | Description |
| --- | --- | --- |
| [Get Record Indices](actions/get-record-indices.md) | read | Retrieves record indices from a Flatfile sheet. |

### Sheet

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sheet](actions/delete-sheet.md) | delete | Deletes an existing sheet from Flatfile. |
| [Duplicate Sheet](actions/duplicate-sheet.md) | create | Creates a duplicate of a sheet in Flatfile. |
| [Get Sheet](actions/get-sheet.md) | read | Retrieves a specific sheet from Flatfile. |
| [List Sheets](actions/list-sheets.md) | read | Retrieves a list of sheets from Flatfile. |
| [Update Sheet](actions/update-sheet.md) | update | Updates an existing sheet in Flatfile. |

### Sheet Commit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sheet Commits](actions/get-sheet-commits.md) | read | Retrieves commit versions for a sheet in Flatfile. |

### Sheet Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Sheet](actions/validate-sheet.md) | update | Runs validation on a sheet in Flatfile. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Space](actions/archive-space.md) | update | Archives an existing space in Flatfile. |
| [Create Space](actions/create-space.md) | create | Creates a new space in Flatfile. |
| [Delete Space](actions/delete-space.md) | delete | Deletes an existing space from Flatfile. |
| [Get Space](actions/get-space.md) | read | Retrieves a specific space from Flatfile. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves a list of spaces from Flatfile. |
| [Unarchive Space](actions/unarchive-space.md) | update | Unarchives an existing space in Flatfile. |
| [Update Space](actions/update-space.md) | update | Updates an existing space in Flatfile. |

### Workbook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workbook](actions/create-workbook.md) | create | Creates a new workbook in Flatfile. |
| [Delete Workbook](actions/delete-workbook.md) | delete | Deletes an existing workbook from Flatfile. |
| [Get Workbook](actions/get-workbook.md) | read | Retrieves a specific workbook from Flatfile. |
| [List Workbooks](actions/list-workbooks.md) | read | Retrieves a list of workbooks from Flatfile. |
| [Update Workbook](actions/update-workbook.md) | update | Updates an existing workbook in Flatfile. |

### Workbook Commit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workbook Commits](actions/get-workbook-commits.md) | read | Retrieves commits for a workbook in Flatfile. |

