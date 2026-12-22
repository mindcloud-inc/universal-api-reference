# <img src="https://images.mindcloud.co/apps/icons/workadventure-icon_1776954646234.png" alt="WorkAdventure logo" width="28" height="28"> WorkAdventure: Universal API

WorkAdventure is a collaborative virtual world platform. This app wraps the WorkAdventure inbound API and supported map-storage HTTP endpoints for world, member, and map-management workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/workAdventure/latest
- **Category:** Communication / Video Communications
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://workadventu.re
- **Vendor API docs:** https://docs.workadventu.re/developer/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping map storage](actions/ping-map-storage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workAdventure/actions/ping-map-storage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Archive

| Action | Operation | Description |
| --- | --- | --- |
| [Download map archive](actions/download-map-archive.md) | read | Downloads a directory archive from WorkAdventure map storage. |

### Map

| Action | Operation | Description |
| --- | --- | --- |
| [List maps](actions/list-maps.md) | read | Retrieves the cached map inventory for a WorkAdventure world. |
| [Validate map](actions/validate-map.md) | read | Validates a map URL in WorkAdventure. |

### Map Archive

| Action | Operation | Description |
| --- | --- | --- |
| [Upload map archive](actions/upload-map-archive.md) | create | Uploads a ZIP archive to WorkAdventure map storage. |

### Map File

| Action | Operation | Description |
| --- | --- | --- |
| [Copy map file](actions/copy-map-file.md) | create | Copies a file in WorkAdventure map storage. |
| [Delete map file](actions/delete-map-file.md) | delete | Deletes a file from WorkAdventure map storage. |
| [Move map file](actions/move-map-file.md) | update | Moves a file in WorkAdventure map storage. |

### Map Storage

| Action | Operation | Description |
| --- | --- | --- |
| [Ping map storage](actions/ping-map-storage.md) | read | Checks whether WorkAdventure map storage is reachable. |

### Map Storage Index

| Action | Operation | Description |
| --- | --- | --- |
| [Get map storage index](actions/get-map-storage-index.md) | read | Retrieves the WorkAdventure map storage index endpoint. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create member](actions/create-member.md) | create | Creates a member in a WorkAdventure world. |
| [Delete member](actions/delete-member.md) | delete | Deletes a member from a WorkAdventure world. |
| [Get member](actions/get-member.md) | read | Retrieves a member from a WorkAdventure world. |
| [List members](actions/list-members.md) | read | Retrieves members from a WorkAdventure world. |
| [Update member](actions/update-member.md) | update | Updates a member in a WorkAdventure world. |

### Private File

| Action | Operation | Description |
| --- | --- | --- |
| [Get private file](actions/get-private-file.md) | read | Retrieves a private file from WorkAdventure map storage. |

### Stored File

| Action | Operation | Description |
| --- | --- | --- |
| [Get file](actions/get-file.md) | read | Retrieves a file from WorkAdventure map storage. |
| [Upload file](actions/upload-file.md) | update | Uploads or replaces a file in WorkAdventure map storage. |

### Wam File

| Action | Operation | Description |
| --- | --- | --- |
| [Get WAM file](actions/get-wam-file.md) | read | Retrieves a WAM file from WorkAdventure map storage. |
| [Upload WAM file](actions/upload-wam-file.md) | update | Uploads or replaces a WAM file in WorkAdventure map storage. |

### World

| Action | Operation | Description |
| --- | --- | --- |
| [Get world details](actions/get-world-details.md) | read | Retrieves details for a WorkAdventure world by slug. |

