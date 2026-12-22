# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-17-as-14_1776448475244.png" alt="eWeLink logo" width="28" height="28"> eWeLink: Universal API

Control and manage eWeLink / SONOFF smart-home devices, homes, rooms, groups, sharing, messages, and device status through the CoolKit eWeLink API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eWeLink/latest
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ewelink.cc/
- **Vendor API docs:** https://github.com/CoolKit-Technologies/eWeLink-API/blob/main/en/APICenterV2.md

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Information](actions/get-user-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-user-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Clean Device Operating History](actions/clean-device-operating-history.md) | delete | Deletes device operating history from eWeLink. |
| [Get Device Operating History](actions/get-device-operating-history.md) | read | Retrieves device operating history from eWeLink. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Add GSM Device](actions/add-gsm-device.md) | create | Creates a new GSM device in eWeLink. |
| [Add WiFi Device](actions/add-wifi-device.md) | create | Creates a new Wi-Fi device in eWeLink. |
| [Batch Update Device Or Group Status](actions/batch-update-device-or-group-status.md) | update | Updates device or group statuses in batch in eWeLink. |
| [Change Device Tags](actions/change-device-tags.md) | update | Updates device tags in eWeLink. |
| [Delete Device](actions/delete-device.md) | delete | Deletes an existing device from eWeLink. |
| [Get Device Or Group Status](actions/get-device-or-group-status.md) | read | Retrieves device or group status from eWeLink. |
| [Get Device OTA Update Information](actions/get-device-ota-update-information.md) | read | Retrieves device OTA update information from eWeLink. |
| [Get Specified Things](actions/get-specified-things.md) | read | Retrieves specified things from eWeLink. |
| [Get Thing List](actions/get-thing-list.md) | read | Retrieves things from eWeLink. |
| [HomePage](actions/homepage.md) | read | Retrieves homepage device data from eWeLink. |
| [Move Things](actions/move-things.md) | update | Updates room assignments for things in eWeLink. |
| [Sort Things In Home](actions/sort-things-in-home.md) | update | Updates thing order in an eWeLink home. |
| [Update Device Name Or Room](actions/update-device-name-or-room.md) | update | Updates a device name or room in eWeLink. |
| [Update Device Or Group Status](actions/update-device-or-group-status.md) | update | Updates device or group status in eWeLink. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group](actions/add-group.md) | create | Creates a new group in eWeLink. |
| [Change Group Name](actions/change-group-name.md) | update | Updates a group name in eWeLink. |
| [Change Group Status](actions/change-group-status.md) | update | Updates group status in eWeLink. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from eWeLink. |
| [Get Group List](actions/get-group-list.md) | read | Retrieves groups from eWeLink. |
| [Update Group Device List](actions/update-group-device-list.md) | update | Updates a group device list in eWeLink. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Add Home](actions/add-home.md) | create | Creates a new home in eWeLink. |
| [Add Room](actions/add-room.md) | create | Creates a new room in eWeLink. |
| [Change Home Name](actions/change-home-name.md) | update | Updates a home name in eWeLink. |
| [Change Room Name](actions/change-room-name.md) | update | Updates a room name in eWeLink. |
| [Delete Home](actions/delete-home.md) | delete | Deletes an existing home from eWeLink. |
| [Delete Room](actions/delete-room.md) | delete | Deletes an existing room from eWeLink. |
| [Get Homes And Rooms](actions/get-homes-and-rooms.md) | read | Retrieves homes and rooms from eWeLink. |
| [Sort Rooms](actions/sort-rooms.md) | update | Updates room order in eWeLink. |
| [Switch Current Home](actions/switch-current-home.md) | update | Updates the current home in eWeLink. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Messages](actions/get-messages.md) | read | Retrieves messages from eWeLink. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Sharing](actions/cancel-sharing.md) | delete | Deletes a sharing permission from eWeLink. |
| [Change Sharing Permission](actions/change-sharing-permission.md) | update | Updates a sharing permission in eWeLink. |
| [Share Devices](actions/share-devices.md) | create | Creates a device sharing entry in eWeLink. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Dispatch Service](actions/dispatch-service.md) | read | Retrieves dispatch service information from eWeLink. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Logout](actions/logout.md) | delete | Ends the current user session in eWeLink. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Change Password](actions/change-password.md) | update | Updates the user password in eWeLink. |
| [Get User Information](actions/get-user-information.md) | read | Retrieves user information from eWeLink. |
| [Update User Information](actions/update-user-information.md) | update | Updates user information in eWeLink. |

