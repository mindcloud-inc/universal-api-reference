# <img src="https://images.mindcloud.co/apps/icons/emailchef_1774543689373.png" alt="Emailchef logo" width="28" height="28"> Emailchef: Universal API

Emailchef is an email marketing platform for managing lists, contacts, segments, campaigns, imports, and transactional sends.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emailchef/latest
- **Category:** Marketing
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://emailchef.com/
- **Vendor API docs:** https://emailchef.com/integration/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailchef/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Campaign](actions/clone-campaign.md) | create | Creates a cloned campaign in Emailchef. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Emailchef. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Emailchef. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Emailchef. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves all campaigns from Emailchef. |
| [Schedule Campaign](actions/schedule-campaign.md) | update | Schedules a campaign in Emailchef. |
| [Send Campaign](actions/send-campaign.md) | update | Sends a campaign in Emailchef. |
| [Send Test Campaign](actions/send-test-campaign.md) | update | Sends a test campaign email in Emailchef. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Emailchef. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Emailchef. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Emailchef. |
| [Import Contacts](actions/import-contacts.md) | create | Imports contacts into an Emailchef list. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Emailchef. |
| [Unsubscribe Contact From List](actions/unsubscribe-contact-from-list.md) | update | Unsubscribes a contact from an Emailchef list. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Emailchef. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new mailing list in Emailchef. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing mailing list from Emailchef. |
| [Get List](actions/get-list.md) | read | Retrieves a mailing list from Emailchef. |
| [Get List Stats](actions/get-list-stats.md) | read | Retrieves mailing list statistics from Emailchef. |
| [List Lists](actions/list-lists.md) | read | Retrieves all mailing lists from Emailchef. |
| [Update List](actions/update-list.md) | update | Updates an existing mailing list in Emailchef. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new segment in Emailchef. |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from Emailchef. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments for a list from Emailchef. |
| [Update Segment](actions/update-segment.md) | update | Updates an existing segment in Emailchef. |

