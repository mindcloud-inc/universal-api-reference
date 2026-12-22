# <img src="https://images.mindcloud.co/apps/icons/issue-badge_1775079793026.png" alt="IssueBadge logo" width="28" height="28"> IssueBadge: Universal API

Create, issue, and verify digital badges and certificates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/issueBadge/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://issuebadge.com/
- **Vendor API docs:** https://app.issuebadge.com/docs/api-documentation.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Badges](actions/list-badges.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/issueBadge/actions/list-badges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Badge

| Action | Operation | Description |
| --- | --- | --- |
| [Create Badge](actions/create-badge.md) | create |  |
| [List Badges](actions/list-badges.md) | read |  |

### Badge Issuance

| Action | Operation | Description |
| --- | --- | --- |
| [Issue Badge to Recipient](actions/issue-badge-to-recipient.md) | create |  |

