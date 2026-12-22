# <img src="https://images.mindcloud.co/apps/icons/icon-2_1776821171461.png" alt="Mailcoach logo" width="28" height="28"> Mailcoach: Universal API

Manage email lists, subscribers, campaigns, and templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailcoach/latest
- **Category:** Communication / Email Communications
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mailcoach.app
- **Vendor API docs:** https://www.mailcoach.app/api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailcoach/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Email List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email List](actions/create-email-list.md) | create | Creates a new email list in Mailcoach. |
| [Delete Email List](actions/delete-email-list.md) | delete | Deletes an email list from Mailcoach. |
| [Get Email List](actions/get-email-list.md) | read | Retrieves an email list from Mailcoach. |
| [List Email Lists](actions/list-email-lists.md) | read | Retrieves all email lists from Mailcoach. |
| [Update Email List](actions/update-email-list.md) | update | Updates an existing email list in Mailcoach. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags To Subscriber](actions/add-tags-to-subscriber.md) | update | Adds tags to a subscriber in Mailcoach. |
| [Confirm Subscriber](actions/confirm-subscriber.md) | update | Confirms an existing subscriber in Mailcoach. |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in a Mailcoach email list. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes a subscriber from Mailcoach. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from Mailcoach. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from a Mailcoach email list. |
| [Remove Tags From Subscriber](actions/remove-tags-from-subscriber.md) | update | Removes tags from a subscriber in Mailcoach. |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | update | Unsubscribes an existing subscriber in Mailcoach. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in Mailcoach. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Mailcoach. |
| [Delete Template](actions/delete-template.md) | delete | Deletes a template from Mailcoach. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Mailcoach. |
| [List Templates](actions/list-templates.md) | read | Retrieves all templates from Mailcoach. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Mailcoach. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current authenticated user from Mailcoach. |

