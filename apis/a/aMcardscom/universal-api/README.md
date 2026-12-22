# <img src="https://images.mindcloud.co/apps/icons/a-mcardscom_1774031857421.png" alt="AMcards.com logo" width="28" height="28"> AMcards.com: Universal API

Send greeting cards, manage contacts, and trigger AMcards campaigns

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aMcardscom/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://amcards.com
- **Vendor API docs:** https://staging.amcards.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aMcardscom/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a specific campaign from AMcards.com. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaign records from your AMcards.com account. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card](actions/get-card.md) | read | Retrieves a specific card from AMcards.com. |
| [List Cards](actions/list-cards.md) | read | Retrieves cards from your AMcards.com account. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card Template Category](actions/get-card-template-category.md) | read | Retrieves a specific card template category from AMcards.com. |
| [List Card Template Categories](actions/list-card-template-categories.md) | read | Retrieves card template categories from AMcards.com. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in AMcards.com. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from AMcards.com. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a specific contact from AMcards.com. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from your AMcards.com account. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in AMcards.com by search query. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in AMcards.com. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new contact group in AMcards.com. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing contact group from AMcards.com. |
| [Get Group](actions/get-group.md) | read | Retrieves a specific contact group from AMcards.com. |
| [List Groups](actions/list-groups.md) | read | Retrieves your contact groups from AMcards.com. |
| [Update Group](actions/update-group.md) | update | Updates an existing contact group in AMcards.com. |

### Mailing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mailing](actions/get-mailing.md) | read | Retrieves a specific mailing from AMcards.com. |
| [List Mailings](actions/list-mailings.md) | read | Retrieves mailings from your AMcards.com account. |

### Public Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Templates](actions/list-public-templates.md) | read | Retrieves public card templates from AMcards.com. |

### Quicksend Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Quicksend Templates](actions/list-quicksend-templates.md) | read | Retrieves Quicksend templates from your AMcards.com account. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves template records from your AMcards.com account. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a specific user from AMcards.com. |
| [List Users](actions/list-users.md) | read | Retrieves authorized user records from AMcards.com. |

