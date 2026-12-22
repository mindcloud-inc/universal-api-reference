# <img src="https://images.mindcloud.co/apps/icons/jo4io_1775246772053.png" alt="jo4.io logo" width="28" height="28"> jo4.io: Universal API

jo4.io is a URL shortener and link management API for creating short links, tracking conversions, managing custom domains, webhooks, API keys, teams, and transfer requests.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jo4io/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://jo4.io
- **Vendor API docs:** https://jo4-api.jo4.io/swagger-ui/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List API Keys](actions/list-api-keys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/list-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### A/b Test

| Action | Operation | Description |
| --- | --- | --- |
| [Create A/B Test](actions/create-ab-test.md) | create |  |
| [Declare A/B Test Winner](actions/declare-winner.md) | update |  |
| [Get A/B Test Stats](actions/get-ab-test-stats.md) | read |  |
| [Pause A/B Test](actions/pause-ab-test.md) | update |  |
| [Promote A/B Test Winner](actions/promote-winner.md) | update |  |
| [Resume A/B Test](actions/resume-ab-test.md) | update |  |

### A/b Test Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Add A/B Test Variant](actions/add-variant.md) | create |  |
| [List A/B Test Variants](actions/get-variants.md) | read |  |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create |  |
| [List API Keys](actions/list-api-keys.md) | read |  |

### Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversions](actions/get-conversions.md) | read |  |
| [Record Conversion](actions/record-conversion-1.md) | create |  |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Add Domain](actions/add-domain.md) | create |  |
| [List Domains](actions/get-domains.md) | read |  |
| [Verify Domain](actions/verify-domain.md) | update |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create |  |
| [List My Teams](actions/get-my-teams.md) | read |  |

### Team Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Invitations](actions/get-invitations.md) | read |  |
| [Invite Member](actions/invite-member.md) | create |  |

### Transfer Request

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Transfer Request](actions/approve-request.md) | update |  |
| [Create Transfer Request](actions/create-request.md) | create |  |
| [Reject Transfer Request](actions/reject-request.md) | update |  |

### Url

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Import URLs](actions/bulk-import.md) | create |  |
| [Create URL](actions/create-url.md) | create |  |
| [Delete URL](actions/delete-url.md) | delete |  |
| [List My URLs](actions/get-my-urls.md) | read |  |
| [Refresh URL Metadata](actions/refresh-metadata.md) | update |  |
| [Update URL](actions/update-url.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [List My Webhooks](actions/get-my-webhooks.md) | read |  |

