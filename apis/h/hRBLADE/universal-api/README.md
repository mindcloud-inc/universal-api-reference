# <img src="https://images.mindcloud.co/apps/icons/hrblade-icon-filled-256_1775239523872.png" alt="HRBLADE logo" width="28" height="28"> HRBLADE: Universal API

HRBLADE hiring platform API for jobs, candidates, responses, users, and company administration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hRBLADE/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hrblade.com
- **Vendor API docs:** https://hrblade.com/docs/developers/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRBLADE/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Candidates

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Candidates By Email](actions/invite-candidates-by-email.md) | create |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Config](actions/get-config.md) | read |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Get Job](actions/get-job.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |
| [Remove Job](actions/remove-job.md) | delete |  |
| [Update Job](actions/update-job.md) | update |  |
| [Update Job Status](actions/update-job-status.md) | update |  |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response](actions/get-response.md) | read |  |
| [Update Response Rating](actions/update-response-rating.md) | update |  |
| [Update Response Status](actions/update-response-status.md) | update |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Login](actions/login.md) | create |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update User Settings](actions/update-user-settings.md) | update |  |

