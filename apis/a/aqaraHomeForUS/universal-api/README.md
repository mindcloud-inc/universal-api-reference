# <img src="https://images.mindcloud.co/apps/icons/aqara-home-for-us_1776374851211.png" alt="Aqara Home for US logo" width="28" height="28"> Aqara Home for US: Universal API

Aqara Home for US

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aqaraHomeForUS/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://us.aqara.com/
- **Vendor API docs:** https://opendoc.aqara.com/en/docs/developmanual/apiIntroduction/APIUsageGuide.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Positions](actions/list-positions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForUS/actions/list-positions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Linkage](actions/create-linkage.md) | create | Creates a new linkage in Aqara Home for US. |
| [List Scenes by Position](actions/list-scenes-by-position.md) | read | Retrieves scenes from Aqara Home for US by position. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Check Device Binding](actions/check-device-binding.md) | read | Retrieves Aqara hub binding status from a bind key. |
| [Disable Hub Add-Device Mode](actions/disable-hub-add-device-mode.md) | update | Disables hub add-device mode in Aqara Home for US. |
| [Enable Hub Add-Device Mode](actions/enable-hub-add-device-mode.md) | update | Enables hub add-device mode in Aqara Home for US. |
| [Get Device Bind Key](actions/get-device-bind-key.md) | read | Retrieves a bind key for adding an Aqara hub. |
| [Get Device Info](actions/get-device-info.md) | read | Retrieves device details from Aqara Home for US. |
| [Get Device Sub-Info](actions/get-device-sub-info.md) | read | Retrieves Aqara sub-device details for a gateway. |
| [List Supported Gateways](actions/list-supported-gateways.md) | read | Retrieves gateways that support an Aqara sub-device. |
| [Set Device Name](actions/set-device-name.md) | update | Updates a device name in Aqara Home for US. |
| [Set Device Position](actions/set-device-position.md) | update | Updates a device position in Aqara Home for US. |
| [Unbind Device](actions/unbind-device.md) | delete | Deletes an Aqara device binding from its gateway. |

### Positions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Position](actions/create-position.md) | create | Creates a new position in Aqara Home for US. |
| [Delete Position](actions/delete-position.md) | delete | Deletes an existing position from Aqara Home for US. |
| [Get Position Details](actions/get-position-details.md) | read | Retrieves Aqara Home for US position details by ID. |
| [List Positions](actions/list-positions.md) | read | Retrieves subordinate positions from Aqara Home for US. |
| [Set Position Time Zone](actions/set-position-time-zone.md) | update | Updates a top-level position time zone in Aqara Home for US. |
| [Update Position](actions/update-position.md) | update | Updates an existing position in Aqara Home for US. |

### Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [List IFTTT Actions](actions/list-ifttt-actions.md) | read | Retrieves IFTTT actions for an Aqara object model. |

### Releases

| Action | Operation | Description |
| --- | --- | --- |
| [Query Firmware Versions](actions/query-firmware-versions.md) | read | Retrieves firmware versions for an Aqara device model. |

### Resource Allocations

| Action | Operation | Description |
| --- | --- | --- |
| [Control Resource Device](actions/control-resource-device.md) | update | Updates an Aqara device through resource controls. |
| [Get Resource History](actions/get-resource-history.md) | read | Retrieves historical resource values from an Aqara device. |
| [Get Resource Info](actions/get-resource-info.md) | read | Retrieves resource details for an Aqara device. |
| [Get Resource Names](actions/get-resource-names.md) | read | Retrieves default resource names for an Aqara device. |
| [Get Resource Statistics](actions/get-resource-statistics.md) | read | Retrieves resource statistics from an Aqara device. |
| [Get Resource Value](actions/get-resource-value.md) | read | Retrieves current resource values from an Aqara device. |
| [Set Resource Info](actions/set-resource-info.md) | update | Updates resource information for an Aqara device. |
| [Subscribe Resource Reports](actions/subscribe-resource-reports.md) | create | Creates a resource report subscription in Aqara Home for US. |
| [Unsubscribe Resource Reports](actions/unsubscribe-resource-reports.md) | delete | Deletes a resource report subscription from Aqara Home for US. |

### Triggers

| Action | Operation | Description |
| --- | --- | --- |
| [List IFTTT Triggers](actions/list-ifttt-triggers.md) | read | Retrieves IFTTT triggers for an Aqara object model. |

