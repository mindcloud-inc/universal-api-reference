# <img src="https://images.mindcloud.co/apps/icons/we-be-home_1776363887662.png" alt="WeBeHome logo" width="28" height="28"> WeBeHome: Universal API

WeBeHome is a smart home and security platform for monitoring locations, devices, automations, users, alerts, and gateway status across connected homes or buildings.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/weBeHome/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 88
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.webehome.com/en
- **Vendor API docs:** https://www.webehome.com/en/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Customer Configuration](actions/get-customer-configuration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-customer-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "HtmlTable": "no",
    "Heading": "Yes"
  }
}'
```

## Actions (88)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create Device Token](actions/create-device-token.md) | create |  |
| [Delete Web Token](actions/delete-web-token.md) | delete |  |
| [Login Account User](actions/login-account-user.md) | create |  |
| [Logout User Token](actions/logout-user-token.md) | delete |  |

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Set Auto Sun Device List](actions/get-action-set-auto-sun-device-list.md) | read |  |
| [Get Action Set Device List](actions/get-action-set-device-list.md) | read |  |
| [Get Action Set Light Sensor Device List](actions/get-action-set-light-sensor-device-list.md) | read |  |
| [Get Action Set Thermostat Device List](actions/get-action-set-thermostat-device-list.md) | read |  |
| [Get Heating Zone Related Door Windows](actions/get-heating-zone-related-door-windows.md) | read |  |
| [List Action Sets](actions/list-action-sets.md) | read |  |
| [Load Action](actions/load-action.md) | read |  |
| [Load Action Set](actions/load-action-set.md) | read |  |
| [Remove Action](actions/remove-action.md) | delete |  |
| [Remove Action Set](actions/remove-action-set.md) | delete |  |
| [Save Action](actions/save-action.md) | update |  |
| [Save Action Set](actions/save-action-set.md) | update |  |
| [Save Action Set Show In Main](actions/save-action-set-show-in-main.md) | update |  |
| [Save Heating Zone Related Door Windows](actions/save-heating-zone-related-door-windows.md) | update |  |
| [Start Scene Action Set](actions/start-scene-action-set.md) | update |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create New Customer Token](actions/create-new-customer-token.md) | create |  |
| [Get Customer Configuration](actions/get-customer-configuration.md) | read |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Add Device](actions/add-device.md) | create |  |
| [Add Device Event](actions/add-device-event.md) | create |  |
| [Cancel Device Add](actions/cancel-device-add.md) | delete |  |
| [Cancel Device Remove](actions/cancel-device-remove.md) | delete |  |
| [Change Device Status](actions/change-device-status.md) | update |  |
| [Delete User Device](actions/delete-user-device.md) | delete |  |
| [Get Base Unit Configuration](actions/get-base-unit-configuration.md) | read |  |
| [Get Device Status](actions/get-device-status.md) | read |  |
| [Load Device Advanced Settings](actions/load-device-advanced-settings.md) | read |  |
| [Remove Device](actions/remove-device.md) | delete |  |
| [Save Device Advanced Settings](actions/save-device-advanced-settings.md) | update |  |
| [Save Device Favorite](actions/save-device-favorite.md) | update |  |
| [Save Device Relations](actions/save-device-relations.md) | update |  |
| [Save Device Show In Main](actions/save-device-show-in-main.md) | update |  |
| [Save User Device](actions/save-user-device.md) | update |  |
| [Set Device Value](actions/set-device-value.md) | update |  |
| [Set Switch Status](actions/set-switch-status.md) | update |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Data](actions/get-event-data.md) | read |  |
| [Get Reference Events](actions/get-reference-events.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Arm Location Away](actions/arm-location-away.md) | update |  |
| [Arm Location Home](actions/arm-location-home.md) | update |  |
| [Clear Location Status](actions/clear-location-status.md) | update |  |
| [Disarm Location](actions/disarm-location.md) | update |  |
| [Get Location Connection Info](actions/get-location-connection-info.md) | read |  |
| [Get Location Device List](actions/get-location-device-list.md) | read |  |
| [Get Location Devices](actions/get-location-devices.md) | read |  |
| [Get Location Events](actions/get-location-events.md) | read |  |
| [Get Location Status](actions/get-location-status.md) | read |  |
| [Load Location](actions/load-location.md) | read |  |
| [Pair Location Gateway](actions/pair-location-gateway.md) | update |  |
| [Register Location Webhook](actions/register-location-webhook.md) | create |  |
| [Request Location Permission](actions/request-location-permission.md) | create |  |
| [Save Location](actions/save-location.md) | update |  |
| [Save Location Device List](actions/save-location-device-list.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Change Group Status](actions/change-group-status.md) | update |  |
| [Check Login Name Availability](actions/check-login-name-availability.md) | read |  |
| [Get Add Device Documentation Content](actions/get-add-device-documentation-content.md) | read |  |
| [Get Add Device Documentation List](actions/get-add-device-documentation-list.md) | read |  |
| [Get FAQ Article](actions/get-faq-article.md) | read |  |
| [Get FAQ Category Tree](actions/get-faq-category-tree.md) | read |  |
| [Get Measurement Data](actions/get-measurement-data.md) | read |  |
| [Get Remove Device Documentation Content](actions/get-remove-device-documentation-content.md) | read |  |
| [Initialize Video Support Session](actions/initialize-video-support-session.md) | create |  |
| [List Countries](actions/list-countries.md) | read |  |
| [List Geo Names](actions/list-geo-names.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |
| [List Time Zones](actions/list-time-zones.md) | read |  |
| [Load Group](actions/load-group.md) | read |  |
| [Load Terms Of Service](actions/load-terms-of-service.md) | read |  |
| [Poll Video Support For Other Part](actions/poll-video-support-for-other-part.md) | read |  |
| [Save Group](actions/save-group.md) | update |  |
| [Send Contact Request](actions/send-contact-request.md) | create |  |
| [Track Analytics Event](actions/track-analytics-event.md) | create |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Accept User Terms Of Service](actions/accept-user-terms-of-service.md) | update |  |
| [Change User Email And Password](actions/change-user-email-and-password.md) | update |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Dismiss User Message](actions/dismiss-user-message.md) | update |  |
| [Get User Messages](actions/get-user-messages.md) | read |  |
| [Get User Notification List](actions/get-user-notification-list.md) | read |  |
| [Get User Roles](actions/get-user-roles.md) | read |  |
| [Invite User](actions/invite-user.md) | create |  |
| [List Users](actions/list-users-for-location.md) | read |  |
| [Load User](actions/load-user.md) | read |  |
| [Load User Terms Of Service](actions/load-user-terms-of-service.md) | read |  |
| [Revoke User Access](actions/revoke-user-access.md) | delete |  |
| [Save User](actions/save-user.md) | update |  |
| [Set User Notification](actions/set-user-notification.md) | update |  |

