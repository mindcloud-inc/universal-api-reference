# <img src="https://images.mindcloud.co/apps/icons/images-1_1773349494626.png" alt="Zoho Campaigns logo" width="28" height="28"> Zoho Campaigns: Universal API

Create, send, and track email marketing campaigns

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoCampaigns/latest
- **Category:** Marketing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/campaigns/
- **Vendor API docs:** https://www.zoho.com/campaigns/help/developers/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Mailing Lists](actions/list-mailing-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCampaigns/actions/list-mailing-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a campaign in Zoho Campaigns. |
| [Get Campaign Details](actions/get-campaign-details.md) | read | Retrieves campaign details from Zoho Campaigns. |
| [Get Last Campaign Report](actions/get-last-campaign-report.md) | read | Retrieves the last campaign report from Zoho Campaigns. |
| [List Campaign Reports](actions/list-campaign-reports.md) | read | Retrieves campaign reports from Zoho Campaigns. |
| [List Recent Campaigns](actions/list-recent-campaigns.md) | read | Retrieves recent campaigns from Zoho Campaigns. |
| [List Recently Sent Campaigns](actions/list-recently-sent-campaigns.md) | read | Retrieves recently sent campaigns from Zoho Campaigns. |
| [Schedule Campaign](actions/schedule-campaign.md) | update | Schedules a campaign in Zoho Campaigns. |
| [Send Campaign](actions/send-campaign.md) | update | Sends a campaign in Zoho Campaigns. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add List Contacts in Bulk](actions/add-list-contacts-in-bulk.md) | create | Adds contacts to a Zoho Campaigns list in bulk. |
| [Get Campaign Recipients Data](actions/get-campaign-recipients-data.md) | read | Retrieves campaign recipient data from Zoho Campaigns. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a Zoho Campaigns list. |
| [Subscribe Contact to List](actions/subscribe-contact-to-list.md) | create | Subscribes a contact to a Zoho Campaigns list. |
| [Unsubscribe Contact from List](actions/unsubscribe-contact-from-list.md) | update | Unsubscribes a contact from a Zoho Campaigns list. |

### Contact Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Fields](actions/list-contact-fields.md) | read | Retrieves all contact fields from Zoho Campaigns. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Segment Contacts](actions/list-segment-contacts.md) | read | Retrieves contacts from a Zoho Campaigns segment. |
| [Move Contact to Do Not Mail](actions/move-contact-to-do-not-mail.md) | update | Moves a contact to Zoho Campaigns do-not-mail. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Add New List and Contacts](actions/add-new-list-and-contacts.md) | create | Creates a mailing list and contacts in Zoho Campaigns. |
| [Get Total Contacts](actions/get-total-contacts.md) | read | Retrieves total contacts from a Zoho Campaigns list. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Update List Details](actions/update-list-details.md) | update | Updates a Zoho Campaigns mailing list. |

### Mailing List

| Action | Operation | Description |
| --- | --- | --- |
| [List Mailing Lists](actions/list-mailing-lists.md) | read | Retrieves mailing lists from Zoho Campaigns. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segment Details](actions/get-segment-details.md) | read | Retrieves segment details from Zoho Campaigns. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Topics](actions/create-topics.md) | create | Creates marketing topics in Zoho Campaigns. |
| [List Topics](actions/list-topics.md) | read | Retrieves marketing topics from Zoho Campaigns. |

