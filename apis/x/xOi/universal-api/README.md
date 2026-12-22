# <img src="https://images.mindcloud.co/apps/icons/x-oi_1786031804983.png" alt="XOi logo" width="28" height="28"> XOi: Universal API

Connect XOi Vision to manage jobs, content, users, shares, and Live calls.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xOi/latest
- **Category:** Support / Field Service
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://xoi.io/
- **Vendor API docs:** https://integration-docs.xoi.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Content](actions/get-content.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xOi/actions/get-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contentIds[]": [
      "string"
    ]
  }
}'
```

## Actions (31)

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content](actions/get-content.md) | read |  |

### Content Media Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content Media URLs](actions/get-content-media-urls.md) | read |  |

### Documentation

| Action | Operation | Description |
| --- | --- | --- |
| [List Documentation](actions/list-documentation.md) | read |  |
| [List Documentation by Date Range](actions/list-documentation-by-date-range.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Groups](actions/get-groups.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Delete Job](actions/delete-job.md) | delete |  |
| [Get Job](actions/get-job.md) | read |  |
| [Get Job ID by External ID](actions/get-job-id-by-external-id.md) | read |  |
| [Get Job IDs](actions/get-job-ids.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |
| [List Jobs by Customer Name](actions/list-jobs-by-customer-name.md) | read |  |
| [List Jobs by Date Range](actions/list-jobs-by-date-range.md) | read |  |
| [List Jobs by Job Location](actions/list-jobs-by-job-location.md) | read |  |
| [List Jobs by Work Order](actions/list-jobs-by-work-order.md) | read |  |
| [Update Job](actions/update-job.md) | update |  |

### Job Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Summary](actions/get-job-summary.md) | read |  |
| [Get Workflow Job Summary](actions/get-workflow-job-summary.md) | read |  |

### Knowledge Base Content

| Action | Operation | Description |
| --- | --- | --- |
| [Search Knowledge Base](actions/search-knowledge-base.md) | read |  |

### Live Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Live Call Data](actions/get-live-call-data.md) | read |  |
| [Prepare Live Call](actions/prepare-live-call.md) | create |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | create |  |

### Share Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Knowledge Base Share Link](actions/create-knowledge-base-share-link.md) | create |  |
| [Create Multi-Job Share Link](actions/create-multi-job-share-link.md) | create |  |
| [Create Share Link](actions/create-share-link.md) | create |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [Get Users by Email](actions/get-users-by-email.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Content Webhook History](actions/list-content-webhook-history.md) | read |  |
| [List Jobs Webhook History](actions/list-jobs-webhook-history.md) | read |  |

### Workflow Reporting Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Reporting Data](actions/get-workflow-reporting-data.md) | read |  |

