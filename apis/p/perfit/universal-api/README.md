# <img src="https://images.mindcloud.co/apps/icons/images_1773938117618.jpeg" alt="Perfit logo" width="28" height="28"> Perfit: Universal API

Manage contacts, audiences, and email activity in Perfit

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/perfit/latest
- **Category:** Marketing
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://perfit.com/es
- **Vendor API docs:** https://developers.myperfit.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Account Activity](actions/list-account-activity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/perfit/actions/list-account-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "account": "string"
  }
}'
```

## Actions (8)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Activity](actions/list-account-activity.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Interest To Contact](actions/add-interest-to-contact.md) | update |  |
| [Create Or Update Contact In List](actions/create-or-update-contact-in-list.md) | create |  |
| [Unsubscribe Contact](actions/unsubscribe-contact.md) | update |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Send Custom Trigger Event](actions/send-custom-trigger-event.md) | create |  |

### Interest

| Action | Operation | Description |
| --- | --- | --- |
| [Create Interest](actions/create-interest.md) | create |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create |  |

