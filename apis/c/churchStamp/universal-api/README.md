# <img src="https://images.mindcloud.co/apps/icons/church-stamp_1776880568545.png" alt="ChurchStamp logo" width="28" height="28"> ChurchStamp: Universal API

Automated direct-mail follow-up platform for sending ChurchStamp postcard campaigns.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/churchStamp/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://churchstamp.com/
- **Vendor API docs:** https://churchstampapi.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Details](actions/get-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/churchStamp/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Campaign](actions/get-a-campaign.md) | read | Retrieves campaign details from ChurchStamp by campaign ID. |
| [Get Campaigns](actions/get-campaigns.md) | read | Retrieves a list of campaigns from ChurchStamp. |

### Campaign Mail

| Action | Operation | Description |
| --- | --- | --- |
| [Send Mail](actions/send-mail.md) | create | Sends campaign mail to a recipient in ChurchStamp. |

### Design

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a Design](actions/delete-a-design.md) | delete | Deletes an existing design from ChurchStamp by design ID. |
| [Get a Design](actions/get-a-design.md) | read | Retrieves design details from ChurchStamp by design ID. |
| [Get Designs](actions/get-designs.md) | read | Retrieves a collection of designs from ChurchStamp. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves authenticated user details from ChurchStamp. |

