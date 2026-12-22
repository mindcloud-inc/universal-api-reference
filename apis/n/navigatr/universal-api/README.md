# <img src="https://images.mindcloud.co/apps/icons/navigatr_1777053591399.png" alt="Navigatr logo" width="28" height="28"> Navigatr: Universal API

Create, issue, and manage digital badges and learning pathways

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/navigatr/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.navigatr.org
- **Vendor API docs:** https://api.navigatr.app/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Detail](actions/get-user-detail.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/navigatr/actions/get-user-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "0"
  }
}'
```

## Actions (5)

### Badge

| Action | Operation | Description |
| --- | --- | --- |
| [List Badge Assertions](actions/list-badge-assertions.md) | read |  |
| [List Badges](actions/list-badges.md) | read |  |

### Badge Assertion

| Action | Operation | Description |
| --- | --- | --- |
| [List User Badges](actions/list-user-badges.md) | read |  |

### Community

| Action | Operation | Description |
| --- | --- | --- |
| [List User Communities](actions/list-user-communities.md) | read |  |

### User Detail

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Detail](actions/get-user-detail.md) | read | Retrieves user details from Navigatr. |

