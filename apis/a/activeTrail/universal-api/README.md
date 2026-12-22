# <img src="https://images.mindcloud.co/apps/icons/active-trail_1773848702049.png" alt="ActiveTrail logo" width="28" height="28"> ActiveTrail: Universal API

Manage contacts, groups, campaigns, and messages in ActiveTrail

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/activeTrail/latest
- **Category:** Marketing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.activetrail.com
- **Vendor API docs:** https://webapi.mymarketing.co.il/api/docs/Guides

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/list-campaigns/run" \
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

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read | Retrieves account email and SMS balances from ActiveTrail. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from ActiveTrail. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves a list of campaigns from ActiveTrail. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in ActiveTrail. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in ActiveTrail. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from ActiveTrail. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from ActiveTrail. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from ActiveTrail. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in ActiveTrail. |

### Contact Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Contacts](actions/import-contacts.md) | create | Imports contacts into a group in ActiveTrail. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in ActiveTrail. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from ActiveTrail. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from ActiveTrail. |
| [List Groups](actions/list-groups.md) | read | Retrieves a list of groups from ActiveTrail. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in ActiveTrail. |

### Group Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact to Group](actions/add-contact-to-group.md) | create | Adds a contact to a group in ActiveTrail. |
| [List Group Members](actions/list-group-members.md) | read | Retrieves members of a group from ActiveTrail. |
| [Remove Member from Group](actions/remove-member-from-group.md) | delete | Removes a member from a group in ActiveTrail. |

### Mailing List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mailing List](actions/create-mailing-list.md) | create | Creates a new mailing list in ActiveTrail. |
| [Delete Mailing List](actions/delete-mailing-list.md) | delete | Deletes an existing mailing list from ActiveTrail. |
| [Get Mailing List](actions/get-mailing-list.md) | read | Retrieves a mailing list from ActiveTrail. |
| [List Mailing Lists](actions/list-mailing-lists.md) | read | Retrieves mailing lists from ActiveTrail. |

### Operational Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email Operational Message to Contacts](actions/send-email-operational-message-to-contacts.md) | create | Sends an operational email to contacts in ActiveTrail. |

