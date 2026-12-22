# <img src="https://images.mindcloud.co/apps/icons/linkbreakers-symbol_1776873663088.png" alt="Linkbreakers logo" width="28" height="28"> Linkbreakers: Universal API

Create, track, and manage QR-code links and visitor journeys

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linkbreakers/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://linkbreakers.com
- **Vendor API docs:** https://linkbreakers.com/help/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Links](actions/list-links.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/list-links/run" \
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

### Directory

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Directory](actions/create-directory.md) | create | Creates a new directory in Linkbreakers. |
| [List Directories](actions/list-directories.md) | read | Retrieves a list of directories from Linkbreakers. |
| [Update a Directory](actions/update-directory.md) | update | Updates an existing directory in Linkbreakers. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves a list of events from Linkbreakers. |

### Event Trace

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Traces](actions/list-event-traces.md) | read | Retrieves a list of event traces from Linkbreakers. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Multiple Links](actions/create-multiple-links.md) | create | Creates multiple new links in Linkbreakers. |
| [Create a New Contact Card Link](actions/create-new-contact-card-link.md) | create | Creates a new contact card link in Linkbreakers. |
| [Create a New Link](actions/create-new-link.md) | create | Creates a new link in Linkbreakers. |
| [Delete a Link](actions/delete-link.md) | delete | Deletes an existing link from Linkbreakers. |
| [Get Link Details](actions/get-link-details.md) | read | Retrieves detailed link information from Linkbreakers. |
| [List Links](actions/list-links.md) | read | Retrieves a list of links from Linkbreakers. |
| [Update a Link](actions/update-link.md) | update | Updates an existing link in Linkbreakers. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [List Media Files](actions/list-media-files.md) | read | Retrieves a list of media files from Linkbreakers. |
| [Upload a Media File](actions/upload-media-file.md) | create | Uploads a media file to Linkbreakers. |

### Shortlink Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Check Shortlink Availability](actions/check-shortlink-availability.md) | read | Checks whether a shortlink is available in Linkbreakers. |

### Visitor

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Visitor](actions/get-visitor.md) | read | Retrieves detailed visitor information from Linkbreakers. |
| [Identify Visitor](actions/identify-visitor.md) | create | Identifies a visitor record within Linkbreakers. |
| [List Visitors](actions/list-visitors.md) | read | Retrieves a list of visitors from Linkbreakers. |
| [Update a Visitor](actions/update-visitor.md) | update | Updates an existing visitor in Linkbreakers. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Webhook](actions/create-webhook.md) | create | Creates a new webhook in Linkbreakers. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from Linkbreakers. |
| [Update a Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Linkbreakers. |

### Workflow Step

| Action | Operation | Description |
| --- | --- | --- |
| [Create a New Workflow Step](actions/create-new-workflow-step.md) | create | Creates a new workflow step in Linkbreakers. |
| [List Workflow Steps for a Link](actions/list-workflow-steps-for-a-link.md) | read | Retrieves workflow steps for a link in Linkbreakers. |

