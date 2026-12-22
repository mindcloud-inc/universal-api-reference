# <img src="https://images.mindcloud.co/apps/icons/zoho-people-1024x1024_1775229135610.png" alt="Zoho People logo" width="28" height="28"> Zoho People: Universal API

Manage employee records, leave, attendance, and HR forms

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoPeople/latest
- **Category:** Human Resources / HRIS
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/people/
- **Vendor API docs:** https://www.zoho.com/people/api/overview.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization Info](actions/get-organization-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-organization-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Attendance Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add Attendance Entries](actions/add-attendance-entries.md) | create | Creates attendance entries in Zoho People. |
| [Add Attendance Entry by Punch In or Out](actions/add-attendance-entry-by-punch-in-or-out.md) | create | Creates attendance entries by punch direction in Zoho People. |
| [Get Attendance Entries](actions/get-attendance-entries.md) | read | Retrieves attendance entries from Zoho People. |
| [Get Specific Attendance Entry](actions/get-specific-attendance-entry.md) | read | Retrieves an attendance entry from Zoho People. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Fields](actions/get-form-fields.md) | read | Retrieves fields for a Zoho People form. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Zoho People. |

### Form Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Record](actions/create-form-record.md) | create | Creates a record in a Zoho People form. |
| [Get Form Record](actions/get-form-record.md) | read | Retrieves a record from a Zoho People form. |
| [Get Related Form Records](actions/get-related-form-records.md) | read | Retrieves related records from a Zoho People form. |
| [List Form Records](actions/list-form-records.md) | read | Retrieves records from a Zoho People form. |
| [Search Form Records](actions/search-form-records.md) | read | Finds records in a Zoho People form. |
| [Update Form Record](actions/update-form-record.md) | update | Updates a record in a Zoho People form. |

### Form Record Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Record Count](actions/get-record-count.md) | read | Retrieves record count for a Zoho People form. |

### Leave Request

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Leave Request](actions/cancel-leave-request.md) | update | Cancels a leave request in Zoho People. |
| [Create Leave Request](actions/create-leave-request.md) | create | Creates a leave request in Zoho People. |
| [Delete Leave Request](actions/delete-leave-request.md) | delete | Deletes a leave request from Zoho People. |
| [Get Leave Requests](actions/get-leave-requests.md) | read | Retrieves leave requests from Zoho People. |
| [Get Specific Leave Request](actions/get-specific-leave-request.md) | read | Retrieves a leave request from Zoho People. |
| [Update Leave Request](actions/update-leave-request.md) | update | Updates a leave request in Zoho People. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Info](actions/get-organization-info.md) | read | Retrieves organization details from Zoho People. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Leave Type Summary](actions/get-leave-type-summary.md) | read | Retrieves leave type summary from Zoho People. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Views](actions/list-form-views.md) | read | Retrieves views for a Zoho People form. |
| [List Views](actions/list-views.md) | read | Retrieves views from Zoho People. |

