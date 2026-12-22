# <img src="https://images.mindcloud.co/apps/icons/campaign-refinery_1776802662900.png" alt="Campaign Refinery logo" width="28" height="28"> Campaign Refinery: Universal API

Email marketing and automation platform for contacts, tags, goals, forms, broadcasts, and API-driven email utilities.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/campaignRefinery/latest
- **Category:** Marketing
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://campaignrefinery.com/
- **Vendor API docs:** https://developers.campaignrefinery.com/reference/api-summary

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contacts](actions/get-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attribute](actions/create-attribute.md) | create | Creates a new attribute in Campaign Refinery. |
| [Get Attribute by Name](actions/get-attribute-by-name.md) | read | Retrieves an attribute by name from Campaign Refinery. |
| [Get Attributes](actions/get-attributes.md) | read | Retrieves all attributes from Campaign Refinery. |
| [Update Attribute](actions/update-attribute.md) | update | Updates an existing attribute in Campaign Refinery. |

### Attribute Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attribute Group](actions/create-attribute-group.md) | create | Creates a new attribute group in Campaign Refinery. |
| [Get Attribute Groups](actions/get-attribute-groups.md) | read | Retrieves attribute groups from Campaign Refinery. |

### Broadcast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Broadcasts](actions/get-broadcasts.md) | read | Retrieves all broadcasts from Campaign Refinery. |

### Broadcast Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Broadcast Stats](actions/get-broadcast-stats.md) | read | Retrieves broadcast stats from Campaign Refinery. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Form to Contact](actions/add-form-to-contact.md) | update | Adds a form to a contact in Campaign Refinery. |
| [Add Goal to Contact](actions/add-goal-to-contact.md) | update | Adds a goal to a contact in Campaign Refinery. |
| [Add Tag to Contact](actions/add-tag-to-contact.md) | update | Adds a tag to a contact in Campaign Refinery. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Campaign Refinery. |
| [Get Contact by Email](actions/get-contact-by-email.md) | read | Retrieves a contact by email from Campaign Refinery. |
| [Get Contacts](actions/get-contacts.md) | read | Retrieves all contacts from Campaign Refinery. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Campaign Refinery. |

### Contact Ranking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Ranked Contacts](actions/get-top-ranked-contacts.md) | read | Retrieves top ranked contacts from Campaign Refinery. |

### Contact Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe Contact](actions/subscribe-contact.md) | create | Subscribes an existing contact in Campaign Refinery. |

### Contact Tag Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Tag from Contact](actions/delete-tag-from-contact.md) | delete | Deletes a tag from a contact in Campaign Refinery. |

### Daily Points

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Points](actions/get-daily-points.md) | read | Retrieves daily points from Campaign Refinery. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in Campaign Refinery. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from Campaign Refinery. |
| [Get Form by Name](actions/get-form-by-name.md) | read | Retrieves a form by name from Campaign Refinery. |
| [Get Forms](actions/get-forms.md) | read | Retrieves all forms from Campaign Refinery. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in Campaign Refinery. |

### Goal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Goal](actions/create-goal.md) | create | Creates a new goal in Campaign Refinery. |
| [Get Goal by ID](actions/get-goal-by-id.md) | read | Retrieves a goal by ID from Campaign Refinery. |
| [Get Goal by Name](actions/get-goal-by-name.md) | read | Retrieves a goal by name from Campaign Refinery. |
| [Get Goals](actions/get-goals.md) | read | Retrieves all goals from Campaign Refinery. |
| [Update Goal](actions/update-goal.md) | update | Updates an existing goal in Campaign Refinery. |

### Points Balance Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Points Balance CSV](actions/export-points-balance-csv.md) | read | Retrieves the points balance CSV from Campaign Refinery. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Campaign Refinery. |
| [Get Contact Tags](actions/get-contact-tags.md) | read | Retrieves tags for a contact from Campaign Refinery. |
| [Get Tag by Name](actions/get-tag-by-name.md) | read | Retrieves a tag by name from Campaign Refinery. |
| [Get Tags](actions/get-tags.md) | read | Retrieves all tags from Campaign Refinery. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Campaign Refinery. |

