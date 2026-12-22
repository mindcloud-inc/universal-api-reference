# <img src="https://images.mindcloud.co/apps/icons/blueink_1774629406395.png" alt="Blueink logo" width="28" height="28"> Blueink: Universal API

Send, sign, and manage eSignature bundles and templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blueink/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.blueink.com
- **Vendor API docs:** https://developer.blueink.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bundles](actions/list-bundles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueink/actions/list-bundles/run" \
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

### Bundle

| Action | Operation | Description |
| --- | --- | --- |
| [Add Bundle Tags](actions/add-bundle-tags.md) | update | Adds tags to a Blueink bundle. |
| [Cancel Bundle](actions/cancel-bundle.md) | update | Cancels an existing bundle in Blueink. |
| [Create Bundle](actions/create-bundle.md) | create | Creates a new bundle in Blueink. |
| [Create Bundle from Envelope Template](actions/create-bundle-from-envelope-template.md) | create | Creates a Blueink bundle from an envelope template. |
| [List Bundles](actions/list-bundles.md) | read | Retrieves bundles from your Blueink account. |
| [Remove Bundle Tags](actions/remove-bundle-tags.md) | update | Removes tags from a Blueink bundle. |
| [Retrieve Bundle](actions/retrieve-bundle.md) | read | Retrieves an existing bundle from Blueink. |
| [Update Bundle](actions/update-bundle.md) | update | Updates an existing bundle in Blueink. |

### Bundle Data

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Bundle Data](actions/retrieve-bundle-data.md) | read | Retrieves field data for a Blueink bundle. |

### Bundle Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Bundle Events](actions/list-bundle-events.md) | read | Retrieves event history for a Blueink bundle. |

### Bundle File

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Bundle Files](actions/retrieve-bundle-files.md) | read | Retrieves files for a Blueink bundle. |

### Envelope Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Envelope Templates](actions/list-envelope-templates.md) | read | Retrieves available envelope templates from Blueink. |

### Packet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Embedded Signing URL](actions/create-embedded-signing-url.md) | create | Creates an embedded signing URL for a Blueink packet. |
| [Retrieve Packet](actions/retrieve-packet.md) | read | Retrieves an existing packet from Blueink. |
| [Send Reminder](actions/send-packet-reminder.md) | update | Sends a reminder for a Blueink packet. |
| [Update Packet](actions/update-packet.md) | update | Updates an existing packet in Blueink. |

### Packet Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Packet Certificate of Evidence](actions/retrieve-packet-certificate-of-evidence.md) | read | Retrieves a packet certificate of evidence from Blueink. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in Blueink. |
| [Delete Person](actions/delete-person.md) | delete | Deletes an existing person from Blueink. |
| [List Persons](actions/list-persons.md) | read | Retrieves persons from your Blueink account. |
| [Retrieve Person](actions/retrieve-person.md) | read | Retrieves an existing person from Blueink. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in Blueink. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Templates](actions/list-document-templates.md) | read | Retrieves available document templates from Blueink. |
| [Retrieve Document Template](actions/retrieve-document-template.md) | read | Retrieves a document template from Blueink. |

