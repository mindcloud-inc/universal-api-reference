# <img src="https://images.mindcloud.co/apps/icons/ubiqod-logo-2_1777931089279.png" alt="Ubiqod by Skiply logo" width="28" height="28"> Ubiqod by Skiply: Universal API

Ubiqod by Skiply connects Skiply IoT buttons, Qods, trackers, sites, badge lists, PIN code lists, and dispatch events to third-party automation workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ubiqodBySkiply/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ubiqod.com/
- **Vendor API docs:** https://learn.microsoft.com/en-us/connectors/ubiqodbyskiply/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Badge Lists](actions/list-badge-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-badge-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Badge List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Badges To Badge List](actions/add-badges-to-badge-list.md) | update |  |
| [Create Badge List](actions/create-badge-list.md) | create |  |
| [Delete Badge List](actions/delete-badge-list.md) | delete |  |
| [Delete Badges From Badge List](actions/delete-badges-from-badge-list.md) | delete |  |
| [List Badge Lists](actions/list-badge-lists.md) | read |  |
| [Update Badge List](actions/update-badge-list.md) | update |  |
| [Update Badges In Badge List](actions/update-badges-in-badge-list.md) | update |  |

### Dispatch

| Action | Operation | Description |
| --- | --- | --- |
| [List Automation Dispatches](actions/list-automation-dispatches.md) | read |  |

### Interface

| Action | Operation | Description |
| --- | --- | --- |
| [List Interfaces](actions/list-interfaces.md) | read |  |

### Pin Code List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Codes To PIN Code List](actions/add-codes-to-pin-code-list.md) | update |  |
| [Create PIN Code List](actions/create-pin-code-list.md) | create |  |
| [Delete Codes From PIN Code List](actions/delete-codes-from-pin-code-list.md) | delete |  |
| [Delete PIN Code List](actions/delete-pin-code-list.md) | delete |  |
| [Get PIN Code List](actions/get-pin-code-list.md) | read |  |
| [List PIN Code Lists](actions/list-pin-code-lists.md) | read |  |
| [Update Codes In PIN Code List](actions/update-codes-in-pin-code-list.md) | update |  |
| [Update PIN Code List](actions/update-pin-code-list.md) | update |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create |  |
| [Delete Site](actions/delete-site.md) | delete |  |
| [Get Site](actions/get-site.md) | read |  |
| [List Sites](actions/list-sites.md) | read |  |
| [Update Site](actions/update-site.md) | update |  |

### Tracker

| Action | Operation | Description |
| --- | --- | --- |
| [Create QR Code Tracker](actions/create-qr-code-tracker.md) | create |  |
| [Delete Tracker](actions/delete-tracker.md) | delete |  |
| [Get Tracker](actions/get-tracker.md) | read |  |
| [List Trackers](actions/list-trackers.md) | read |  |
| [Update Tracker](actions/update-tracker.md) | update |  |

