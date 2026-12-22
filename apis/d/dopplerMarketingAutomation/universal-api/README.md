# <img src="https://images.mindcloud.co/apps/icons/doppler_1776187241195.jpeg" alt="Doppler Marketing Automation logo" width="28" height="28"> Doppler Marketing Automation: Universal API

Doppler Marketing Automation connects to Doppler's REST API for email marketing account resources such as lists, subscribers, fields, tasks, and unsubscribed contacts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dopplerMarketingAutomation/latest
- **Category:** Marketing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fromdoppler.com
- **Vendor API docs:** https://restapi.fromdoppler.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Account Home

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Home](actions/get-account-home.md) | read | Retrieves account details from Doppler Marketing Automation. |

### Api Index

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Index](actions/get-api-index.md) | read | Retrieves the Doppler API index. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Associate Subscriber](actions/associate-subscriber.md) | create | Creates a subscriber association in Doppler Marketing Automation. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from Doppler Marketing Automation. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from a Doppler Marketing Automation list. |
| [List Unsubscribed Subscribers](actions/list-unsubscribed-subscribers.md) | read | Retrieves unsubscribed subscribers from Doppler Marketing Automation. |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | update | Updates a subscriber to unsubscribed in Doppler Marketing Automation. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields](actions/list-fields.md) | read | Retrieves fields from Doppler Marketing Automation. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in Doppler Marketing Automation. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from Doppler Marketing Automation. |
| [Get List](actions/get-list.md) | read | Retrieves a list from Doppler Marketing Automation. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from Doppler Marketing Automation. |
| [Update List](actions/update-list.md) | update | Updates an existing list in Doppler Marketing Automation. |

### Subscriber Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Subscribers](actions/import-subscribers.md) | create | Creates a subscriber import job in Doppler Marketing Automation. |
| [Import Subscribers To List](actions/import-subscribers-to-list.md) | create | Creates a subscriber import job in Doppler Marketing Automation. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Doppler Marketing Automation. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Doppler Marketing Automation. |

### Unsubscribed Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Unsubscribed Subscribers](actions/import-unsubscribed-subscribers.md) | create | Creates an unsubscribed import job in Doppler Marketing Automation. |

