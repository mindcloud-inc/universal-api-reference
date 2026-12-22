# <img src="https://images.mindcloud.co/apps/icons/id-dju-u-u4-logos_1775148850846.png" alt="Cloutly logo" width="28" height="28"> Cloutly: Universal API

Drive, monitor, respond to, and showcase customer reviews

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloutly/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloutly.com
- **Vendor API docs:** https://docs.cloutly.com/reviews-sdk-for-marketplace-websites

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Businesses](actions/list-businesses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloutly/actions/list-businesses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Create Business](actions/create-business.md) | create | Creates a new business in Cloutly. |
| [Get Business](actions/get-business.md) | read | Retrieves business details from the Cloutly marketplace. |
| [Get Business OAuth Link](actions/get-business-oauth-link.md) | read | Retrieves a business source auth link from Cloutly. |
| [List Businesses](actions/list-businesses.md) | read | Retrieves businesses connected to your Cloutly account. |

### Health Check

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Verifies Cloutly API key authentication setup. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews for connected sources in Cloutly. |

### Review Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Send Review Invite](actions/send-review-invite.md) | create | Creates a customer review invite in Cloutly. |

