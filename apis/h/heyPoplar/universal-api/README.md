# <img src="https://images.mindcloud.co/apps/icons/hey-poplar_1774553066452.png" alt="HeyPoplar logo" width="28" height="28"> HeyPoplar: Universal API

Send direct mail, manage audiences, and track customer orders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/heyPoplar/latest
- **Category:** Marketing
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://heypoplar.com
- **Vendor API docs:** https://docs.heypoplar.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Organization](actions/get-current-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyPoplar/actions/get-current-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from HeyPoplar. |

### Audience Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Audience Member](actions/create-audience-member.md) | create | Creates an audience member in HeyPoplar. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from HeyPoplar. |
| [List Active Campaigns](actions/list-active-campaigns.md) | read | Retrieves active campaigns from HeyPoplar. |

### Campaign Creative

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Creatives](actions/list-campaign-creatives.md) | read | Retrieves creatives for a HeyPoplar campaign. |

### Data Subject Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Subject Request](actions/create-data-subject-request.md) | create | Creates a data subject request in HeyPoplar. |
| [Get Data Subject Request Status](actions/get-data-subject-request-status.md) | read | Retrieves a data subject request status from HeyPoplar. |

### Do Not Mail Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Add Do Not Mail Entry](actions/add-do-not-mail-entry.md) | create | Creates a do-not-mail entry in HeyPoplar. |

### Mailing

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mailer](actions/create-mailer.md) | create | Creates a new mailer in HeyPoplar. |
| [Get Mailing](actions/get-mailing.md) | read | Retrieves a mailing from HeyPoplar. |
| [List Campaign Mailings](actions/list-campaign-mailings.md) | read | Retrieves mailings for a HeyPoplar campaign. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in HeyPoplar. |
| [Delete Order](actions/delete-order.md) | delete | Deletes an order from HeyPoplar. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in HeyPoplar. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Organization](actions/get-current-organization.md) | read | Retrieves the current organization from HeyPoplar. |

