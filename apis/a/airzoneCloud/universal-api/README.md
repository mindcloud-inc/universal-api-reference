# <img src="https://images.mindcloud.co/apps/icons/airzone-cloud-icon_1776362601184.png" alt="Airzone Cloud logo" width="28" height="28"> Airzone Cloud: Universal API

Airzone Cloud Web API wrapper for installations, devices, locations, and user profile operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airzoneCloud/latest
- **Category:** Support / Field Service
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.airzonecloud.com/
- **Vendor API docs:** https://developers.airzonecloud.com/docs/web-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Update Device Parameter](actions/update-device-parameter.md) | update | Updates a device parameter in Airzone Cloud. |

### Device Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Configuration](actions/get-device-configuration.md) | read | Retrieves device configuration from Airzone Cloud. |

### Device Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Status](actions/get-device-status.md) | read | Retrieves a device's state from Airzone Cloud. |

### Installation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Installation](actions/get-installation.md) | read | Retrieves a user's installation relation from Airzone Cloud. |
| [List Installations](actions/list-installations.md) | read | Retrieves confirmed user installations from Airzone Cloud. |
| [Update Installation](actions/update-installation.md) | update | Updates all climate zones in an installation in Airzone Cloud. |

### Installation Group

| Action | Operation | Description |
| --- | --- | --- |
| [Update Installation Group](actions/update-installation-group.md) | update | Updates all devices in an installation group in Airzone Cloud. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Installation Location](actions/get-installation-location.md) | read | Retrieves an installation location from Airzone Cloud. |

### Session Token Pair

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session Token Pair](actions/create-session-token-pair.md) | create | Creates a session token pair in Airzone Cloud. |
| [Refresh Session Token Pair](actions/refresh-session-token-pair.md) | create | Creates a refreshed session token pair in Airzone Cloud. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user profile from Airzone Cloud. |

### User Session

| Action | Operation | Description |
| --- | --- | --- |
| [Logout User](actions/logout-user.md) | delete | Deletes the current user session from Airzone Cloud. |

### Webserver Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webserver Status](actions/get-webserver-status.md) | read | Retrieves webserver status and config from Airzone Cloud. |

