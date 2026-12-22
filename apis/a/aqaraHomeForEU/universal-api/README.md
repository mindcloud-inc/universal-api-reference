# <img src="https://images.mindcloud.co/apps/icons/aqara-home-for-us-1776374851211_1776430634956.png" alt="Aqara Home for EU logo" width="28" height="28"> Aqara Home for EU: Universal API

Aqara Home EU app wrapper for Aqara account authorization and the Aqara open API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aqaraHomeForEU/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://eu.aqara.com/en-eu
- **Vendor API docs:** https://opendoc.aqara.cn/en/docs/developmanual/apiDocument.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Device Info](actions/query-device-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForEU/actions/query-device-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token](actions/config-auth-get-token.md) | create |  |

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/config-auth-create-account.md) | create |  |

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Get IFTTT Actions](actions/query-ifttt-action.md) | read |  |

### Authorization Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auth Code](actions/config-auth-get-auth-code.md) | read |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Rename Device](actions/config-device-name.md) | update |  |
| [Check Device Bind Status](actions/query-device-bind.md) | read |  |
| [Get Device Bind Key](actions/query-device-bind-key.md) | read |  |
| [Get Device Info](actions/query-device-info.md) | read |  |
| [Get Sub-Device Info](actions/query-device-sub-info.md) | read |  |
| [Disable Hub Subdevice Mode](actions/write-device-close-connect.md) | update |  |
| [Enable Hub Subdevice Mode](actions/write-device-open-connect.md) | update |  |
| [Unbind Device](actions/write-device-unbind.md) | delete |  |

### Linkage

| Action | Operation | Description |
| --- | --- | --- |
| [Create Linkage](actions/config-linkage-create.md) | create |  |
| [Delete Linkage](actions/config-linkage-delete.md) | delete |  |
| [Enable Linkage](actions/config-linkage-enable.md) | update |  |
| [Update Linkage](actions/config-linkage-update.md) | update |  |
| [Get Linkage Details](actions/query-linkage-detail.md) | read |  |

### Positions

| Action | Operation | Description |
| --- | --- | --- |
| [Set Device Position](actions/config-device-position.md) | update |  |

### Refresh Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Refresh Token](actions/config-auth-refresh-token.md) | update |  |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Update Resource Info](actions/config-resource-info.md) | update |  |
| [Subscribe Resource](actions/config-resource-subscribe.md) | create |  |
| [Unsubscribe Resource](actions/config-resource-unsubscribe.md) | delete |  |
| [Get Resource History](actions/fetch-resource-history.md) | read |  |
| [Get Resource Statistics](actions/fetch-resource-statistics.md) | read |  |
| [Get Resource Info](actions/query-resource-info.md) | read |  |
| [Get Resource Name](actions/query-resource-name.md) | read |  |
| [Get Resource Value](actions/query-resource-value.md) | read |  |
| [Control Device Resource](actions/write-resource-device.md) | update |  |

### Scene

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scene](actions/config-scene-create.md) | create |  |

### Triggers

| Action | Operation | Description |
| --- | --- | --- |
| [Get IFTTT Triggers](actions/query-ifttt-trigger.md) | read |  |

