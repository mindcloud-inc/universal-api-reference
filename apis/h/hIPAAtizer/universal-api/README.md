# <img src="https://images.mindcloud.co/apps/icons/hipaatizer-icon-filled-256_1775079166574.png" alt="HIPAAtizer logo" width="28" height="28"> HIPAAtizer: Universal API

HIPAAtizer API for HIPAA-compliant forms, submissions, appointments, and related operations for healthcare workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hIPAAtizer/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hipaatizer.com
- **Vendor API docs:** https://github.com/HIPAAtizer/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List All Locations](actions/list-all-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hIPAAtizer/actions/list-all-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Count Future Appointments](actions/count-future-appointments.md) | read | Retrieves the count of future appointments in HIPAAtizer. |
| [Search Appointments](actions/search-appointments.md) | read | Finds appointments in HIPAAtizer by location, service, or date. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List All Locations](actions/list-all-locations.md) | read | Retrieves all account locations from HIPAAtizer. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List All Services](actions/list-all-services.md) | read | Retrieves all available services from HIPAAtizer. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Download Submission CSV](actions/download-submission-csv.md) | read | Retrieves submission data as CSV from HIPAAtizer. |
| [Download Submission Log](actions/download-submission-log.md) | read | Retrieves submission access logs from HIPAAtizer. |
| [Download Submission PDF](actions/download-submission-pdf.md) | read | Retrieves a submission PDF from HIPAAtizer. |
| [Get Submission By ID](actions/get-submission-by-id.md) | read | Retrieves a submission by ID from HIPAAtizer. |
| [List All Workers](actions/list-all-workers.md) | read | Retrieves workers from HIPAAtizer for selected locations. |
| [List New Submissions](actions/list-new-submissions.md) | read | Retrieves new submissions from HIPAAtizer by workflow or location. |
| [Search Submissions](actions/search-submissions.md) | read | Finds submissions in HIPAAtizer by workflow and search criteria. |

