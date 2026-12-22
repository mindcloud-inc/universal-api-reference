# <img src="https://images.mindcloud.co/apps/icons/profile-api_1776802619791.png" alt="profileAPI logo" width="28" height="28"> profileAPI: Universal API

B2B company and person profile enrichment API for finding companies, finding people, and looking up email or phone contact data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/profileAPI/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://profileapi.com/
- **Vendor API docs:** https://documentation.profileapi.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Company Find Jobs](actions/list-company-find-jobs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/list-company-find-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Find Companies](actions/find-companies.md) | read | Finds companies in profileAPI by filter criteria. |

### Company Find Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company Find Job](actions/create-company-find-job.md) | create | Creates a company search job in profileAPI. |
| [Get Company Find Job](actions/get-company-find-job.md) | read | Retrieves a company search job from profileAPI. |
| [Get Latest Company Find Job](actions/get-latest-company-find-job.md) | read | Retrieves the latest company search job from profileAPI. |
| [List Company Find Jobs](actions/list-company-find-jobs.md) | read | Retrieves company search jobs from profileAPI. |

### Email Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Email](actions/lookup-email.md) | read | Finds an email contact in profileAPI by person details. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Find Persons](actions/find-persons.md) | read | Finds persons in profileAPI by filter criteria. |
| [Reverse Lookup Email](actions/reverse-lookup-email.md) | read | Finds a person in profileAPI by email address. |
| [Reverse Lookup Phone](actions/reverse-lookup-phone.md) | read | Finds a person in profileAPI by phone number. |

### Phone Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Phone](actions/lookup-phone.md) | read | Finds a phone contact in profileAPI by person details. |

