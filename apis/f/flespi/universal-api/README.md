# <img src="https://images.mindcloud.co/apps/icons/flespi-icon_1776706125472.png" alt="Flespi logo" width="28" height="28"> Flespi: Universal API

Flespi is a telematics and IoT backend platform with REST APIs for device connectivity, gateway resources, storage, MQTT broker operations, account resources, authentication realms, and AI tools.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flespi/latest
- **Actions:** 365
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://flespi.com
- **Vendor API docs:** https://flespi.com/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List devices](actions/list-devices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flespi/actions/list-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (365)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Accept/deny flespi account rules](actions/create-auth-account-confirm.md) | create |  |
| [Register new flespi account by email](actions/create-auth-account-register.md) | create |  |

### Ai Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get AI logs](actions/get-ai-logs.md) | read |  |

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List assets](actions/list-assets.md) | read |  |

### Asset Log

| Action | Operation | Description |
| --- | --- | --- |
| [List asset logs](actions/list-asset-logs.md) | read |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create new asset](actions/create-gw-assets.md) | create |  |
| [Post Gw Assets Intervals](actions/create-gw-assets-assets-selector-intervals.md) | create |  |
| [Calculate intervals from asset logs](actions/create-gw-assets-assets-selector-logs-calculate.md) | create |  |
| [Delete selected assets](actions/delete-gw-assets-assets-selector.md) | delete |  |
| [List available assets](actions/get-gw-assets-assets-selector.md) | read |  |
| [Get Gw Assets Intervals](actions/get-gw-assets-assets-selector-intervals.md) | read |  |
| [Retrieve asset logs](actions/get-gw-assets-assets-selector-logs.md) | read |  |
| [Modify asset properties](actions/update-gw-assets-assets-selector.md) | update |  |
| [Patch item properties](actions/update-gw-assets-assets-selector2.md) | update |  |

### Billing

| Action | Operation | Description |
| --- | --- | --- |
| [Attempt to charge invoice](actions/create-platform-billing-invoices-invoices-selector-charge.md) | create |  |
| [Retrieve customer billing information](actions/get-platform-billing.md) | read |  |
| [Retrieve issued invoices](actions/get-platform-billing-invoices-invoices-selector.md) | read |  |
| [Fetch payment portal link.](actions/get-platform-billing-payment-portal.md) | read |  |
| [Update customer billing configuration](actions/update-platform-billing.md) | update |  |

### Calcs

| Action | Operation | Description |
| --- | --- | --- |
| [Create calculator configuration](actions/create-gw-calcs.md) | create |  |
| [Assign assets to calc](actions/create-gw-calcs-calcs-selector-assets-calc-assets-selector.md) | create |  |
| [Split calculated intervals on a higher level intervals](actions/create-gw-calcs-calcs-selector-devices-calc-devices-selector-calculate.md) | create |  |
| [Recalculate assigned device intervals](actions/create-gw-calcs-calcs-selector-devices-calc-devices-selector-recalculate.md) | create |  |
| [Assign devices to calculator](actions/create-gw-calcs-calcs-selector-devices-dev-selector.md) | create |  |
| [Assign geofences to calc](actions/create-gw-calcs-calcs-selector-geofences-calc-geofences-selector.md) | create |  |
| [Assign a group of devices to a calculator](actions/create-gw-calcs-calcs-selector-groups-calc-groups-selector.md) | create |  |
| [Calculate intervals from calculator logs](actions/create-gw-calcs-calcs-selector-logs-calculate.md) | create |  |
| [Delete calculator and all calculated intervals from assigned devices](actions/delete-gw-calcs-calcs-selector.md) | delete |  |
| [Unassign assets from calc](actions/delete-gw-calcs-calcs-selector-assets-calc-assets-selector.md) | delete |  |
| [Unassign device from calculator](actions/delete-gw-calcs-calcs-selector-devices-calc-devices-selector.md) | delete |  |
| [Unassign geofences from calc](actions/delete-gw-calcs-calcs-selector-geofences-calc-geofences-selector.md) | delete |  |
| [Unassign a group from calculator](actions/delete-gw-calcs-calcs-selector-groups-calc-groups-selector.md) | delete |  |
| [Retrieve calculator configuration](actions/get-gw-calcs-calcs-selector.md) | read |  |
| [Retrieve assets in calc](actions/get-gw-calcs-calcs-selector-assets-calc-assets-selector.md) | read |  |
| [List devices assigned to calculator](actions/get-gw-calcs-calcs-selector-devices-calc-devices-selector.md) | read |  |
| [Retrieve calculated device intervals](actions/get-gw-calcs-calcs-selector-devices-calc-devices-selector-intervals-calc-device-intervals-selector.md) | read |  |
| [Retrieve geofences in calc](actions/get-gw-calcs-calcs-selector-geofences-calc-geofences-selector.md) | read |  |
| [Fetch groups assigned to the calculator](actions/get-gw-calcs-calcs-selector-groups-calc-groups-selector.md) | read |  |
| [Retrieve calculator logs](actions/get-gw-calcs-calcs-selector-logs.md) | read |  |
| [Update calculator configuration](actions/update-gw-calcs-calcs-selector.md) | update |  |
| [Modify asset data for calc](actions/update-gw-calcs-calcs-selector-assets-calc-assets-selector.md) | update |  |
| [Modify configuration of device assignment to calculator](actions/update-gw-calcs-calcs-selector-devices-calc-devices-selector.md) | update |  |
| [Attach custom parameters to calculated device interval](actions/update-gw-calcs-calcs-selector-devices-calc-devices-selector-intervals-calc-device-intervals-selector-put.md) | update |  |
| [Modify geofence data for calc](actions/update-gw-calcs-calcs-selector-geofences-calc-geofences-selector.md) | update |  |
| [Update assignment of group of devices to calculator](actions/update-gw-calcs-calcs-selector-groups-calc-groups-selector.md) | update |  |
| [Patch item properties](actions/update-gw-calcs-calcs-selector2.md) | update |  |

### Calculator

| Action | Operation | Description |
| --- | --- | --- |
| [List calculators](actions/list-calculators.md) | read |  |

### Calculator Log

| Action | Operation | Description |
| --- | --- | --- |
| [List calculator logs](actions/list-calculator-logs.md) | read |  |

### Callback

| Action | Operation | Description |
| --- | --- | --- |
| [Identity provider callback](actions/get-auth-callback.md) | read |  |
| [Identity provider proxy callback](actions/get-auth-callback-proxy.md) | read |  |

### Cdn

| Action | Operation | Description |
| --- | --- | --- |
| [List CDNs](actions/list-cdns.md) | read |  |

### Cdns

| Action | Operation | Description |
| --- | --- | --- |
| [Create new CDN](actions/create-storage-cdns.md) | create |  |
| [Upload files to CDN](actions/create-storage-cdns-cdn-selector-files.md) | create |  |
| [Calculate intervals from CDN logs](actions/create-storage-cdns-cdn-selector-logs-calculate.md) | create |  |
| [Delete selected CDNs](actions/delete-storage-cdns-cdn-selector.md) | delete |  |
| [Delete files from CDN](actions/delete-storage-cdns-cdn-selector-files.md) | delete |  |
| [List available CDNs](actions/get-storage-cdns-cdn-selector.md) | read |  |
| [List CDN files](actions/get-storage-cdns-cdn-selector-files.md) | read |  |
| [Retrieve CDN logs](actions/get-storage-cdns-cdn-selector-logs.md) | read |  |
| [Modify CDN properties](actions/update-storage-cdns-cdn-selector.md) | update |  |
| [Patch item properties](actions/update-storage-cdns-cdn-selector2.md) | update |  |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List channels](actions/list-channels.md) | read |  |

### Channel Ident

| Action | Operation | Description |
| --- | --- | --- |
| [List channel idents](actions/list-channel-idents.md) | read |  |

### Channel Log

| Action | Operation | Description |
| --- | --- | --- |
| [List channel logs](actions/list-channel-logs.md) | read |  |

### Channel Message

| Action | Operation | Description |
| --- | --- | --- |
| [List channel messages](actions/list-channel-messages.md) | read |  |

### Channel Protocol

| Action | Operation | Description |
| --- | --- | --- |
| [List channel protocols](actions/list-channel-protocols.md) | read |  |

### Channel Protocols

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch available channel protocols](actions/get-gw-channel-protocols-channel-protocols-selector.md) | read |  |
| [Get available device types withing selected channel protocols](actions/get-gw-channel-protocols-channel-protocols-selector-device-types-devtypes-selector.md) | read |  |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Create new channel](actions/create-gw-channels.md) | create |  |
| [Calculate intervals from channel logs](actions/create-gw-channels-ch-selector-logs-calculate.md) | create |  |
| [Delete channels](actions/delete-gw-channels-ch-selector.md) | delete |  |
| [Close TCP connections](actions/delete-gw-channels-ch-selector-connections-conn-selector.md) | delete |  |
| [Delete messages from channel buffer](actions/delete-gw-channels-ch-selector-messages.md) | delete |  |
| [List available channels](actions/get-gw-channels-ch-selector.md) | read |  |
| [List active channel TCP connections](actions/get-gw-channels-ch-selector-connections-conn-selector.md) | read |  |
| [Retrieve raw traffic for ident](actions/get-gw-channels-ch-selector-idents-ch-ident-selector-packets.md) | read |  |
| [List idents reported to the channel](actions/get-gw-channels-ch-selector-idents-channel-ident-selector.md) | read |  |
| [Retrieve channel logs](actions/get-gw-channels-ch-selector-logs.md) | read |  |
| [Read messages from channel buffer](actions/get-gw-channels-ch-selector-messages.md) | read |  |
| [Modify channels properties](actions/update-gw-channels-ch-selector.md) | update |  |
| [Move channel between subaccounts](actions/update-gw-channels-ch-selector-cid.md) | update |  |
| [Patch item properties](actions/update-gw-channels-ch-selector2.md) | update |  |

### Confirm

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm realm user registration](actions/create-realm-realm-public-id-confirm.md) | create |  |

### Container

| Action | Operation | Description |
| --- | --- | --- |
| [List containers](actions/list-containers.md) | read |  |

### Containers

| Action | Operation | Description |
| --- | --- | --- |
| [Create new container](actions/create-storage-containers.md) | create |  |
| [Split container messages into intervals](actions/create-storage-containers-container-selector-calculate.md) | create |  |
| [Calculate intervals from container logs](actions/create-storage-containers-container-selector-logs-calculate.md) | create |  |
| [Post messages to container](actions/create-storage-containers-container-selector-messages.md) | create |  |
| [Delete selected containers](actions/delete-storage-containers-container-selector.md) | delete |  |
| [Delete messages from container](actions/delete-storage-containers-container-selector-messages.md) | delete |  |
| [List available containers](actions/get-storage-containers-container-selector.md) | read |  |
| [Retrieve container logs](actions/get-storage-containers-container-selector-logs.md) | read |  |
| [Retrieve messages from container](actions/get-storage-containers-container-selector-messages.md) | read |  |
| [Modify container properties](actions/update-storage-containers-container-selector.md) | update |  |
| [Patch item properties](actions/update-storage-containers-container-selector2.md) | update |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Post message adressed to flespi support.](actions/create-platform-customer-chat.md) | create |  |
| [Control AI assistant](actions/create-platform-customer-chat-ai-assistant.md) | create |  |
| [Attach file to flespi support chat.](actions/create-platform-customer-chat-file.md) | create |  |
| [Calculate intervals from customer logs](actions/create-platform-customer-logs-calculate.md) | create |  |
| [Retrieve customer account information](actions/get-platform-customer.md) | read |  |
| [Retrieve chat communication history between flespi support and customer.](actions/get-platform-customer-chat.md) | read |  |
| [Retrieve knowledge links](actions/get-platform-customer-chat-knowledge.md) | read |  |
| [Get platform log records.](actions/get-platform-customer-logs.md) | read |  |
| [Get platform statistics records.](actions/get-platform-customer-statistics.md) | read |  |
| [Newslist unsubscription callback](actions/get-platform-customer-unsubscribe.md) | read |  |
| [Modify your customer account information](actions/update-platform-customer.md) | update |  |
| [Indicate that you are typing reply in flespi support chat.](actions/update-platform-customer-chat.md) | update |  |
| [Patch your customer account information](actions/update-platform-customer2.md) | update |  |

### Deleted

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate intervals from deleted item logs](actions/create-platform-deleted-deleted-selector-logs-calculate.md) | create |  |
| [Try to restore deleted items.](actions/create-platform-deleted-deleted-selector-restore.md) | create |  |
| [Get deleted items list. Deleted items are available for logs analyzer up to one month.](actions/get-platform-deleted-deleted-selector.md) | read |  |
| [Get deleted item logs records.](actions/get-platform-deleted-deleted-selector-logs.md) | read |  |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Get devices by selector](actions/get-devices-by-selector.md) | read |  |
| [List devices](actions/list-devices.md) | read |  |

### Device Command Queue Item

| Action | Operation | Description |
| --- | --- | --- |
| [List device command queue](actions/list-device-command-queue.md) | read |  |

### Device Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List device connections](actions/list-device-connections.md) | read |  |

### Device Log

| Action | Operation | Description |
| --- | --- | --- |
| [List device logs](actions/list-device-logs.md) | read |  |

### Device Telemetry

| Action | Operation | Description |
| --- | --- | --- |
| [List device telemetry](actions/list-device-telemetry.md) | read |  |

### Device Type

| Action | Operation | Description |
| --- | --- | --- |
| [List channel protocol device types](actions/list-channel-protocol-device-types.md) | read |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Create new device](actions/create-gw-devices.md) | create |  |
| [Split devices messages into intervals (run reports)](actions/create-gw-devices-dev-selector-calculate.md) | create |  |
| [Send command to the connected device in real-time](actions/create-gw-devices-dev-selector-commands.md) | create |  |
| [Schedule command execution](actions/create-gw-devices-dev-selector-commands-queue.md) | create |  |
| [Assign geofences to device](actions/create-gw-devices-dev-selector-geofences-dev-geofences-selector.md) | create |  |
| [Calculate intervals from device logs](actions/create-gw-devices-dev-selector-logs-calculate.md) | create |  |
| [Upload media file to device](actions/create-gw-devices-dev-selector-media.md) | create |  |
| [Register messages into device](actions/create-gw-devices-dev-selector-messages.md) | create |  |
| [Send SMS command to the device in real-time](actions/create-gw-devices-dev-selector-sms.md) | create |  |
| [Delete selected devices](actions/delete-gw-devices-dev-selector.md) | delete |  |
| [Remove command from queue](actions/delete-gw-devices-dev-selector-commands-queue-devices-commands-queue-selector.md) | delete |  |
| [Close TCP connections](actions/delete-gw-devices-dev-selector-connections-conn-selector.md) | delete |  |
| [Unassign geofences from device](actions/delete-gw-devices-dev-selector-geofences-dev-geofences-selector.md) | delete |  |
| [Delete media files](actions/delete-gw-devices-dev-selector-media.md) | delete |  |
| [Re-read setting value from the device or cancel setting update request](actions/delete-gw-devices-dev-selector-settings-sett-selector.md) | delete |  |
| [Delete device telemetry fields](actions/delete-gw-devices-dev-selector-telemetry-telemetry-selector.md) | delete |  |
| [Retrieve list of queued commands](actions/get-gw-devices-dev-selector-commands-queue-devices-commands-queue-selector.md) | read |  |
| [Get executed or expired commands](actions/get-gw-devices-dev-selector-commands-result.md) | read |  |
| [Get executed or expired command by its ID](actions/get-gw-devices-dev-selector-commands-result-command-id-selector.md) | read |  |
| [List active TCP connections](actions/get-gw-devices-dev-selector-connections-conn-selector.md) | read |  |
| [Retrieve geofences in device](actions/get-gw-devices-dev-selector-geofences-dev-geofences-selector.md) | read |  |
| [Retrieve device logs](actions/get-gw-devices-dev-selector-logs.md) | read |  |
| [List device media files](actions/get-gw-devices-dev-selector-media.md) | read |  |
| [Retrieve messages stored by the device](actions/get-gw-devices-dev-selector-messages.md) | read |  |
| [Retrieve raw device traffic](actions/get-gw-devices-dev-selector-packets.md) | read |  |
| [Retrieve device settings](actions/get-gw-devices-dev-selector-settings-sett-selector.md) | read |  |
| [Generate SMS message text for the command](actions/get-gw-devices-dev-selector-sms.md) | read |  |
| [Retrieve device telemetry](actions/get-gw-devices-dev-selector-telemetry-telemetry-selector.md) | read |  |
| [Modify device properties](actions/update-gw-devices-dev-selector.md) | update |  |
| [Move device between subaccounts](actions/update-gw-devices-dev-selector-cid.md) | update |  |
| [Attach own data to media file](actions/update-gw-devices-dev-selector-media.md) | update |  |
| [Request device to apply new setting value](actions/update-gw-devices-dev-selector-settings-sett-selector.md) | update |  |
| [Modify fields inside device configuration](actions/update-gw-devices-dev-selector2.md) | update |  |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Email verification callback](actions/create-auth-email-confirm.md) | create |  |
| [Email verification fallback](actions/create-auth-email-revert.md) | create |  |
| [Update email stored in the flespi profile](actions/update-auth-email-update.md) | update |  |

### Expression Function

| Action | Operation | Description |
| --- | --- | --- |
| [List expression functions](actions/list-expression-functions.md) | read |  |

### Expressions

| Action | Operation | Description |
| --- | --- | --- |
| [Test expression evaluation](actions/create-storage-expressions-test.md) | create |  |

### Geofence

| Action | Operation | Description |
| --- | --- | --- |
| [List geofences](actions/list-geofences.md) | read |  |

### Geofence Log

| Action | Operation | Description |
| --- | --- | --- |
| [List geofence logs](actions/list-geofence-logs.md) | read |  |

### Geofences

| Action | Operation | Description |
| --- | --- | --- |
| [Create new geofence](actions/create-gw-geofences.md) | create |  |
| [Calculate intervals from geofence logs](actions/create-gw-geofences-geofences-selector-logs-calculate.md) | create |  |
| [Delete selected geofences](actions/delete-gw-geofences-geofences-selector.md) | delete |  |
| [List available geofences](actions/get-gw-geofences-geofences-selector.md) | read |  |
| [Test if the point is inside geofences.](actions/get-gw-geofences-geofences-selector-hittest.md) | read |  |
| [Retrieve geofence logs](actions/get-gw-geofences-geofences-selector-logs.md) | read |  |
| [Modify geofence properties](actions/update-gw-geofences-geofences-selector.md) | update |  |
| [Patch item properties](actions/update-gw-geofences-geofences-selector2.md) | update |  |

### Grantors

| Action | Operation | Description |
| --- | --- | --- |
| [Delete the grantors](actions/delete-platform-grantors-grants-selector.md) | delete |  |
| [Retrieve grantors](actions/get-platform-grantors-grants-selector.md) | read |  |

### Grants

| Action | Operation | Description |
| --- | --- | --- |
| [Create grant](actions/create-platform-grants.md) | create |  |
| [Calculate intervals from grant logs](actions/create-platform-grants-grants-selector-logs-calculate.md) | create |  |
| [Grant items access to subaccount](actions/create-platform-grants-grants-selector-subaccounts-grant-subaccounts-selector.md) | create |  |
| [Delete grant](actions/delete-platform-grants-grants-selector.md) | delete |  |
| [Revoke items access for subaccount](actions/delete-platform-grants-grants-selector-subaccounts-grant-subaccounts-selector.md) | delete |  |
| [Retrieve grants](actions/get-platform-grants-grants-selector.md) | read |  |
| [Retrieve grant logs](actions/get-platform-grants-grants-selector-logs.md) | read |  |
| [Get subaccounts to which items access is granted](actions/get-platform-grants-grants-selector-subaccounts-grant-subaccounts-selector.md) | read |  |
| [Update grant configuration](actions/update-platform-grants-grants-selector.md) | update |  |
| [Patch item properties](actions/update-platform-grants-grants-selector2.md) | update |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List groups](actions/list-groups.md) | read |  |

### Group Log

| Action | Operation | Description |
| --- | --- | --- |
| [List group logs](actions/list-group-logs.md) | read |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create new group](actions/create-gw-groups.md) | create |  |
| [Assign assets to group](actions/create-gw-groups-groups-selector-assets-group-assets-selector.md) | create |  |
| [Assign devices to group](actions/create-gw-groups-groups-selector-devices-group-devices-selector.md) | create |  |
| [Assign geofences to group](actions/create-gw-groups-groups-selector-geofences-group-geofences-selector.md) | create |  |
| [Calculate intervals from group logs](actions/create-gw-groups-groups-selector-logs-calculate.md) | create |  |
| [Delete selected groups](actions/delete-gw-groups-groups-selector.md) | delete |  |
| [Unassign assets from group](actions/delete-gw-groups-groups-selector-assets-group-assets-selector.md) | delete |  |
| [Unassign devices from group](actions/delete-gw-groups-groups-selector-devices-group-devices-selector.md) | delete |  |
| [Unassign geofences from group](actions/delete-gw-groups-groups-selector-geofences-group-geofences-selector.md) | delete |  |
| [List available groups](actions/get-gw-groups-groups-selector.md) | read |  |
| [Retrieve assets in group](actions/get-gw-groups-groups-selector-assets-group-assets-selector.md) | read |  |
| [Retrieve devices in group](actions/get-gw-groups-groups-selector-devices-group-devices-selector.md) | read |  |
| [Retrieve geofences in group](actions/get-gw-groups-groups-selector-geofences-group-geofences-selector.md) | read |  |
| [Retrieve group logs](actions/get-gw-groups-groups-selector-logs.md) | read |  |
| [Modify group properties](actions/update-gw-groups-groups-selector.md) | update |  |
| [Patch item properties](actions/update-gw-groups-groups-selector2.md) | update |  |

### Identity Providers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Identity Provider](actions/create-platform-identity-providers.md) | create |  |
| [Calculate intervals from identity provider logs](actions/create-platform-identity-providers-identity-provider-selector-logs-calculate.md) | create |  |
| [Delete Identity Providers](actions/delete-platform-identity-providers-identity-provider-selector.md) | delete |  |
| [Retrieve Identity Provider](actions/get-platform-identity-providers-identity-provider-selector.md) | read |  |
| [Retrieve identity provider logs](actions/get-platform-identity-providers-identity-provider-selector-logs.md) | read |  |
| [Retrieve identity providers linked with realm](actions/get-realm-realm-public-id-identity-providers.md) | read |  |
| [Retrieve identity provider log in link](actions/get-realm-realm-public-id-identity-providers-identity-provider-id-login.md) | read |  |
| [Update Identity Provider configuration](actions/update-platform-identity-providers-identity-provider-selector.md) | update |  |
| [Patch item properties](actions/update-platform-identity-providers-identity-provider-selector2.md) | update |  |

### Info

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve token information](actions/get-auth-info.md) | read |  |
| [Retrieve realm information](actions/get-realm-realm-public-id-info.md) | read |  |

### Limits

| Action | Operation | Description |
| --- | --- | --- |
| [Create subaccount limit](actions/create-platform-limits.md) | create |  |
| [Calculate intervals from limit logs](actions/create-platform-limits-limits-selector-logs-calculate.md) | create |  |
| [Delete subaccount limits](actions/delete-platform-limits-limits-selector.md) | delete |  |
| [Retrieve subaccount limits](actions/get-platform-limits-limits-selector.md) | read |  |
| [Retrieve subaccount limit logs](actions/get-platform-limits-limits-selector-logs.md) | read |  |
| [Update subaccount limit configuration](actions/update-platform-limits-limits-selector.md) | update |  |
| [Update subaccount limit configuration](actions/update-platform-limits-limits-selector2.md) | update |  |

### Login

| Action | Operation | Description |
| --- | --- | --- |
| [Login to the flespi panel using email and password](actions/create-auth-login-credentials.md) | create |  |
| [Request passwordless login link](actions/create-auth-login-passwordless.md) | create |  |
| [Passwordless login confirmation](actions/create-auth-login-passwordless-confirm.md) | create |  |
| [Authorize realm user](actions/create-realm-realm-public-id-login.md) | create |  |

### Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate intervals from AI logs](actions/create-ai-logs-calculate.md) | create |  |
| [Calculate intervals from MQTT broker logs](actions/create-mqtt-logs-calculate.md) | create |  |

### Mcp

| Action | Operation | Description |
| --- | --- | --- |
| [MCP server for development agents](actions/create-ai-mcp-develop.md) | create |  |
| [MCP server for support agents](actions/create-ai-mcp-support.md) | create |  |

### Mcp Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get AI development MCP schema](actions/get-ai-development-mcp-schema.md) | read |  |
| [Get AI support MCP schema](actions/get-ai-support-mcp-schema.md) | read |  |

### Message Parameters

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch standard message parameters](actions/get-gw-message-parameters-message-parameter-selector.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Publish MQTT message](actions/create-mqtt-messages.md) | create |  |
| [Delete retained MQTT messages](actions/delete-mqtt-messages-messages-selector.md) | delete |  |
| [Get retained messages](actions/get-mqtt-messages-messages-selector.md) | read |  |

### Modem

| Action | Operation | Description |
| --- | --- | --- |
| [List modems](actions/list-modems.md) | read |  |

### Modem Log

| Action | Operation | Description |
| --- | --- | --- |
| [List modem logs](actions/list-modem-logs.md) | read |  |

### Modems

| Action | Operation | Description |
| --- | --- | --- |
| [Create modem](actions/create-gw-modems.md) | create |  |
| [Calculate intervals from modem logs](actions/create-gw-modems-modem-selector-logs-calculate.md) | create |  |
| [Delete modem](actions/delete-gw-modems-modem-selector.md) | delete |  |
| [Retrieve modems](actions/get-gw-modems-modem-selector.md) | read |  |
| [Retrieve modem logs](actions/get-gw-modems-modem-selector-logs.md) | read |  |
| [Update modem configuration](actions/update-gw-modems-modem-selector.md) | update |  |
| [Patch item properties](actions/update-gw-modems-modem-selector2.md) | update |  |

### Mqtt Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get MQTT logs](actions/get-mqtt-logs.md) | read |  |

### Mqtt Retained Message

| Action | Operation | Description |
| --- | --- | --- |
| [List MQTT retained messages](actions/list-mqtt-retained-messages.md) | read |  |

### Mqtt Session

| Action | Operation | Description |
| --- | --- | --- |
| [List MQTT sessions](actions/list-mqtt-sessions.md) | read |  |

### Oauth

| Action | Operation | Description |
| --- | --- | --- |
| [Detach selected OAuth profiles from flespi customer](actions/delete-platform-oauth-oauth-selector.md) | delete |  |
| [Link OAuth account to the flespi account](actions/get-auth-oauth-link.md) | read |  |
| [Login and register to flespi](actions/get-auth-oauth-login.md) | read |  |
| [List supported OAuth providers](actions/get-auth-oauth-providers.md) | read |  |
| [Get customer's OAuth profiles](actions/get-platform-oauth-oauth-selector.md) | read |  |

### Password

| Action | Operation | Description |
| --- | --- | --- |
| [Update profile password](actions/update-auth-password.md) | update |  |

### Plugin

| Action | Operation | Description |
| --- | --- | --- |
| [List plugins](actions/list-plugins.md) | read |  |

### Plugin Log

| Action | Operation | Description |
| --- | --- | --- |
| [List plugin logs](actions/list-plugin-logs.md) | read |  |

### Plugin Types

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch available plugin types](actions/get-gw-plugin-types-plugin-types-selector.md) | read |  |

### Plugins

| Action | Operation | Description |
| --- | --- | --- |
| [Create new plugin](actions/create-gw-plugins.md) | create |  |
| [Assign devices to plugin](actions/create-gw-plugins-plugin-selector-devices-plugin-devices-selector.md) | create |  |
| [Assign geofences to plugin](actions/create-gw-plugins-plugin-selector-geofences-plugin-geofences-selector.md) | create |  |
| [Assign a group of devices to a plugin](actions/create-gw-plugins-plugin-selector-groups-plugin-groups-selector.md) | create |  |
| [Calculate intervals from plugin logs](actions/create-gw-plugins-plugin-selector-logs-calculate.md) | create |  |
| [Delete selected plugins](actions/delete-gw-plugins-plugin-selector.md) | delete |  |
| [Unassign device from group](actions/delete-gw-plugins-plugin-selector-devices-plugin-devices-selector.md) | delete |  |
| [Unassign geofences from plugin](actions/delete-gw-plugins-plugin-selector-geofences-plugin-geofences-selector.md) | delete |  |
| [Unassign a group from plugin](actions/delete-gw-plugins-plugin-selector-groups-plugin-groups-selector.md) | delete |  |
| [List available plugins](actions/get-gw-plugins-plugin-selector.md) | read |  |
| [Retrieve devices in plugin](actions/get-gw-plugins-plugin-selector-devices-plugin-devices-selector.md) | read |  |
| [Retrieve geofences in plugin](actions/get-gw-plugins-plugin-selector-geofences-plugin-geofences-selector.md) | read |  |
| [Fetch groups assigned to the plugin](actions/get-gw-plugins-plugin-selector-groups-plugin-groups-selector.md) | read |  |
| [Retrieve plugin logs](actions/get-gw-plugins-plugin-selector-logs.md) | read |  |
| [Retrieve raw traffic generated by plugin](actions/get-gw-plugins-plugin-selector-packets.md) | read |  |
| [Modify plugin properties](actions/update-gw-plugins-plugin-selector.md) | update |  |
| [Modify full device data for plugin](actions/update-gw-plugins-plugin-selector-devices-plugin-devices-selector.md) | update |  |
| [Modify subset of device data for plugin](actions/update-gw-plugins-plugin-selector-devices-plugin-devices-selector2.md) | update |  |
| [Modify geofence data for plugin](actions/update-gw-plugins-plugin-selector-geofences-plugin-geofences-selector.md) | update |  |
| [Update assignment of group of devices to plugin](actions/update-gw-plugins-plugin-selector-groups-plugin-groups-selector.md) | update |  |
| [Modify fields inside plugin configuration](actions/update-gw-plugins-plugin-selector2.md) | update |  |

### Realms

| Action | Operation | Description |
| --- | --- | --- |
| [Create realm](actions/create-platform-realms.md) | create |  |
| [Bind Identity Provider to the realm](actions/create-platform-realms-realm-selector-identity-providers-realm-identity-provider-selector.md) | create |  |
| [Calculate intervals from realm logs](actions/create-platform-realms-realm-selector-logs-calculate.md) | create |  |
| [Create new role](actions/create-platform-realms-realm-selector-roles.md) | create |  |
| [Create new realm user](actions/create-platform-realms-realm-selector-users.md) | create |  |
| [Log in as user](actions/create-platform-realms-realm-selector-users-user-selector-login.md) | create |  |
| [Log out user](actions/create-platform-realms-realm-selector-users-user-selector-logout.md) | create |  |
| [Delete realm](actions/delete-platform-realms-realm-selector.md) | delete |  |
| [Remove binding of Identity Provider from realms](actions/delete-platform-realms-realm-selector-identity-providers-realm-identity-provider-selector.md) | delete |  |
| [Delete realm roles](actions/delete-platform-realms-realm-selector-roles-role-selector.md) | delete |  |
| [Delete realm users](actions/delete-platform-realms-realm-selector-users-user-selector.md) | delete |  |
| [Unlink identity provider accounts from user](actions/delete-platform-realms-realm-selector-users-user-selector-identity-providers-user-identity-provider-selector.md) | delete |  |
| [Reset user's password](actions/delete-platform-realms-realm-selector-users-user-selector-password.md) | delete |  |
| [Retrieve realm](actions/get-platform-realms-realm-selector.md) | read |  |
| [Retrieve Identity Providers binded to realms](actions/get-platform-realms-realm-selector-identity-providers-realm-identity-provider-selector.md) | read |  |
| [Retrieve realm logs](actions/get-platform-realms-realm-selector-logs.md) | read |  |
| [Retrieve realm roles](actions/get-platform-realms-realm-selector-roles-role-selector.md) | read |  |
| [Retrieve realm users](actions/get-platform-realms-realm-selector-users-user-selector.md) | read |  |
| [Retrieve user confirmation code](actions/get-platform-realms-realm-selector-users-user-selector-confirmation-password.md) | read |  |
| [Get linked identity provider accounts to user](actions/get-platform-realms-realm-selector-users-user-selector-identity-providers-user-identity-provider-selector.md) | read |  |
| [Get confirmation link for third-party Identity Provider account binding](actions/get-platform-realms-realm-selector-users-user-selector-identity-providers-user-identity-provider-selector-confirmation.md) | read |  |
| [Update realm configuration](actions/update-platform-realms-realm-selector.md) | update |  |
| [Modify the binding of Identity Provider to realms](actions/update-platform-realms-realm-selector-identity-providers-realm-identity-provider-selector.md) | update |  |
| [Modify realm role](actions/update-platform-realms-realm-selector-roles-role-selector.md) | update |  |
| [Modify realm role](actions/update-platform-realms-realm-selector-roles-role-selector2.md) | update |  |
| [Modify realm user](actions/update-platform-realms-realm-selector-users-user-selector.md) | update |  |
| [Modify realm user](actions/update-platform-realms-realm-selector-users-user-selector2.md) | update |  |
| [Patch item properties](actions/update-platform-realms-realm-selector2.md) | update |  |

### Regions

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch available flespi regions](actions/get-auth-regions.md) | read |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create persistent MQTT session](actions/create-mqtt-sessions.md) | create |  |
| [Subscribe MQTT session to a topic](actions/create-mqtt-sessions-sessions-selector-subscriptions.md) | create |  |
| [Delete MQTT session](actions/delete-mqtt-sessions-sessions-selector.md) | delete |  |
| [Unsubscribe MQTT session from topic](actions/delete-mqtt-sessions-sessions-selector-subscriptions-subscriptions-selector.md) | delete |  |
| [Retrieve MQTT sessions](actions/get-mqtt-sessions-sessions-selector.md) | read |  |
| [Retrieve MQTT session subscriptions](actions/get-mqtt-sessions-sessions-selector-subscriptions-subscriptions-selector.md) | read |  |

### Stream

| Action | Operation | Description |
| --- | --- | --- |
| [List streams](actions/list-streams.md) | read |  |

### Stream Log

| Action | Operation | Description |
| --- | --- | --- |
| [List stream logs](actions/list-stream-logs.md) | read |  |

### Stream Protocols

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch available stream protocols](actions/get-gw-stream-protocols-stream-protocols-selector.md) | read |  |

### Streams

| Action | Operation | Description |
| --- | --- | --- |
| [Create new stream](actions/create-gw-streams.md) | create |  |
| [Subscribe stream to channel messages](actions/create-gw-streams-stream-selector-channels-stream-channels-selector.md) | create |  |
| [Subscribe stream to device messages](actions/create-gw-streams-stream-selector-devices-stream-devices-selector.md) | create |  |
| [Assign geofences to stream](actions/create-gw-streams-stream-selector-geofences-stream-geofences-selector.md) | create |  |
| [Subscribe stream to group of devices](actions/create-gw-streams-stream-selector-groups-stream-groups-selector.md) | create |  |
| [Calculate intervals from stream logs](actions/create-gw-streams-stream-selector-logs-calculate.md) | create |  |
| [Post messages to stream queue](actions/create-gw-streams-stream-selector-messages.md) | create |  |
| [Delete selected streams](actions/delete-gw-streams-stream-selector.md) | delete |  |
| [Unsubscribe stream from channels](actions/delete-gw-streams-stream-selector-channels-stream-channels-selector.md) | delete |  |
| [Unsubscribe stream from devices](actions/delete-gw-streams-stream-selector-devices-stream-devices-selector.md) | delete |  |
| [Unassign geofences from stream](actions/delete-gw-streams-stream-selector-geofences-stream-geofences-selector.md) | delete |  |
| [Unsubscribe stream from group](actions/delete-gw-streams-stream-selector-groups-stream-groups-selector.md) | delete |  |
| [Remove all messages from the stream queue.](actions/delete-gw-streams-stream-selector-messages.md) | delete |  |
| [List available streams](actions/get-gw-streams-stream-selector.md) | read |  |
| [List channels to which stream is subscribed](actions/get-gw-streams-stream-selector-channels-stream-channels-selector.md) | read |  |
| [List devices to which stream is subscribed](actions/get-gw-streams-stream-selector-devices-stream-devices-selector.md) | read |  |
| [Retrieve geofences in stream](actions/get-gw-streams-stream-selector-geofences-stream-geofences-selector.md) | read |  |
| [List groups to which stream is subscribed](actions/get-gw-streams-stream-selector-groups-stream-groups-selector.md) | read |  |
| [Retrieve stream logs](actions/get-gw-streams-stream-selector-logs.md) | read |  |
| [Retrieve raw traffic generated by stream](actions/get-gw-streams-stream-selector-packets.md) | read |  |
| [Modify stream properties](actions/update-gw-streams-stream-selector.md) | update |  |
| [Modify device data for stream](actions/update-gw-streams-stream-selector-devices-stream-devices-selector.md) | update |  |
| [Modify geofence data for stream](actions/update-gw-streams-stream-selector-geofences-stream-geofences-selector.md) | update |  |
| [Patch item properties](actions/update-gw-streams-stream-selector2.md) | update |  |

### Subaccounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create subaccount](actions/create-platform-subaccounts.md) | create |  |
| [Calculate intervals from subaccount logs](actions/create-platform-subaccounts-subaccounts-selector-logs-calculate.md) | create |  |
| [Delete subaccount](actions/delete-platform-subaccounts-subaccounts-selector.md) | delete |  |
| [Retrieve subaccounts](actions/get-platform-subaccounts-subaccounts-selector.md) | read |  |
| [Get subaccount log records.](actions/get-platform-subaccounts-subaccounts-selector-logs.md) | read |  |
| [Update subaccount configuration](actions/update-platform-subaccounts-subaccounts-selector.md) | update |  |
| [Patch item properties](actions/update-platform-subaccounts-subaccounts-selector2.md) | update |  |

### Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create token](actions/create-platform-tokens.md) | create |  |
| [Calculate intervals from token logs](actions/create-platform-tokens-tokens-selector-logs-calculate.md) | create |  |
| [Delete token](actions/delete-platform-tokens-tokens-selector.md) | delete |  |
| [Retrieve tokens](actions/get-platform-tokens-tokens-selector.md) | read |  |
| [Retrieve token logs](actions/get-platform-tokens-tokens-selector-logs.md) | read |  |
| [Update token configuration](actions/update-platform-tokens-tokens-selector.md) | update |  |
| [Patch item properties](actions/update-platform-tokens-tokens-selector2.md) | update |  |

### Tools

| Action | Operation | Description |
| --- | --- | --- |
| [Consult flespi account expert](actions/create-ai-tools-consult-flespi-account.md) | create |  |
| [Generate flespi expression](actions/create-ai-tools-generate-flespi-expression.md) | create |  |
| [Generate PVM code](actions/create-ai-tools-generate-pvm-code.md) | create |  |
| [Retrieve REST API method schema](actions/create-ai-tools-get-api-schema.md) | create |  |
| [Search for REST API methods](actions/create-ai-tools-search-api-methods.md) | create |  |
| [Search device documentation](actions/create-ai-tools-search-device-documentation.md) | create |  |
| [Search flespi platform documentation](actions/create-ai-tools-search-flespi-documentation.md) | create |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve realm user information](actions/get-realm-realm-public-id-user.md) | read |  |
| [Set realm user password](actions/update-realm-realm-public-id-user.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List webhooks](actions/list-webhooks.md) | read |  |

### Webhooks

| Action | Operation | Description |
| --- | --- | --- |
| [Create webhook](actions/create-platform-webhooks.md) | create |  |
| [Calculate intervals from webhook logs](actions/create-platform-webhooks-webhooks-selector-logs-calculate.md) | create |  |
| [Delete webhook](actions/delete-platform-webhooks-webhooks-selector.md) | delete |  |
| [Retrieve webhooks](actions/get-platform-webhooks-webhooks-selector.md) | read |  |
| [Retrieve webhook logs](actions/get-platform-webhooks-webhooks-selector-logs.md) | read |  |
| [Retrieve raw traffic of actions performed by webhook](actions/get-platform-webhooks-webhooks-selector-packets.md) | read |  |
| [Update webhook configuration](actions/update-platform-webhooks-webhooks-selector.md) | update |  |
| [Patch item properties](actions/update-platform-webhooks-webhooks-selector2.md) | update |  |

