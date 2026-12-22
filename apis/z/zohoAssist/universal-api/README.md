# <img src="https://images.mindcloud.co/apps/icons/zoho-assist_1774038191221.png" alt="Zoho Assist logo" width="28" height="28"> Zoho Assist: Universal API

Zoho Assist is Zoho's remote support and unattended access platform for starting support sessions, managing unattended devices and groups, and retrieving session reports.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoAssist/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://assist.zoho.com/
- **Vendor API docs:** https://www.zoho.com/assist/api/introduction.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoAssist/actions/get-user-info/run" \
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
| [List Unattended Computers](actions/list-unattended-computers.md) | read | Lists unattended computers configured in Zoho Assist. |
| [Update Unattended Computer](actions/update-unattended-computer.md) | update | Updates the display name of an unattended computer in Zoho Assist. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Unattended Computer](actions/delete-unattended-computer.md) | delete | Deletes an unattended computer from Zoho Assist. |
| [Get Device Details](actions/get-device-details.md) | read | Gets details for an unattended device in Zoho Assist. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Unattended Group](actions/create-unattended-group.md) | create | Creates a new unattended computer group in Zoho Assist. |
| [List Unattended Groups](actions/list-unattended-groups.md) | read | Lists existing unattended computer groups in Zoho Assist. |
| [Update Unattended Group](actions/update-unattended-group.md) | update | Updates an existing unattended computer group in Zoho Assist. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Unattended Group](actions/delete-unattended-group.md) | delete | Deletes existing unattended computer groups from Zoho Assist. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Reports](actions/list-session-reports.md) | read | Lists reports for previously conducted Zoho Assist sessions. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a remote support or screen sharing session in Zoho Assist. |
| [Create Unattended Session](actions/create-unattended-session.md) | create | Creates an unattended remote session for a Zoho Assist device. |
| [Schedule Session](actions/schedule-session.md) | create | Schedules a remote support or screen sharing session in Zoho Assist. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Gets details for the current Zoho Assist user. |

