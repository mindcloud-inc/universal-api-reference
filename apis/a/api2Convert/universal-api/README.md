# <img src="https://images.mindcloud.co/apps/icons/api2convert-icon_1776189402884.png" alt="Api2Convert logo" width="28" height="28"> Api2Convert: Universal API

File conversion API for creating conversion jobs, managing inputs, outputs, presets, contracts, statuses, and usage statistics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/api2Convert/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.api2convert.com
- **Vendor API docs:** https://api.api2convert.com/v2/schema

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contracts](actions/get-contracts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api2Convert/actions/get-contracts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contracts](actions/get-contracts.md) | read | Retrieves active contract details from Api2Convert. |

### Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Conversion](actions/create-job-conversion.md) | create | Creates a conversion for a job in Api2Convert. |
| [Delete Job Conversion](actions/delete-job-conversion.md) | delete | Deletes a job conversion from Api2Convert. |
| [Get Conversions](actions/get-conversions.md) | read | Retrieves valid conversion types from Api2Convert. |
| [Get Job Conversion](actions/get-job-conversion.md) | read | Retrieves a job conversion from Api2Convert. |
| [List Job Conversions](actions/list-job-conversions.md) | read | Retrieves conversions for a job from Api2Convert. |
| [Update Job Conversion](actions/update-job-conversion.md) | update | Updates an existing job conversion in Api2Convert. |

### Daily Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Statistics](actions/get-daily-statistics.md) | read | Retrieves statistics for a specific day from Api2Convert. |

### History Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job History](actions/get-job-history.md) | read | Retrieves change history for a job from Api2Convert. |

### Input File

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Input](actions/create-job-input.md) | create | Creates an input file for a job in Api2Convert. |
| [Delete Job Input](actions/delete-job-input.md) | delete | Deletes an input file from a job in Api2Convert. |
| [Get Job Input](actions/get-job-input.md) | read | Retrieves an input file from a job in Api2Convert. |
| [List Job Inputs](actions/list-job-inputs.md) | read | Retrieves input files for a job from Api2Convert. |
| [Update Job Input](actions/update-job-input.md) | update | Updates an input file for a job in Api2Convert. |
| [Update Job Inputs](actions/update-job-inputs.md) | update | Updates input files for a job in Api2Convert. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a new job in Api2Convert. |
| [Delete Job](actions/delete-job.md) | delete | Cancels an existing job in Api2Convert. |
| [Get Job](actions/get-job.md) | read | Retrieves details for a job from Api2Convert. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves active job records from Api2Convert. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in Api2Convert. |

### Monthly Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monthly Statistics](actions/get-monthly-statistics.md) | read | Retrieves statistics for a specific month from Api2Convert. |

### Output File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Job Output](actions/delete-job-output.md) | delete | Deletes an output file from a job in Api2Convert. |
| [Get Job Output](actions/get-job-output.md) | read | Retrieves an output file from a job in Api2Convert. |
| [List Job Outputs](actions/list-job-outputs.md) | read | Retrieves output files for a job from Api2Convert. |
| [Update Job Output](actions/update-job-output.md) | update | Updates an output file for a job in Api2Convert. |
| [Update Job Outputs](actions/update-job-outputs.md) | update | Updates output files for a job in Api2Convert. |

### Preset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Preset](actions/create-preset.md) | create | Creates a new preset in Api2Convert. |
| [Delete Preset](actions/delete-preset.md) | delete | Deletes an existing preset from Api2Convert. |
| [Get Preset](actions/get-preset.md) | read | Retrieves a specific preset from Api2Convert. |
| [List Presets](actions/list-presets.md) | read | Retrieves available conversion presets from Api2Convert. |
| [Update Preset](actions/update-preset.md) | update | Updates an existing preset in Api2Convert. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statuses](actions/get-statuses.md) | read | Retrieves valid job statuses from Api2Convert. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Threads](actions/list-job-threads.md) | read | Retrieves processing threads for a job from Api2Convert. |

### Yearly Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Yearly Statistics](actions/get-yearly-statistics.md) | read | Retrieves statistics for a specific year from Api2Convert. |

