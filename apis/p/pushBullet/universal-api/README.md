# <img src="https://images.mindcloud.co/apps/icons/pushbullet_1773340379813.png" alt="Pushbullet logo" width="28" height="28"> Pushbullet: Universal API

Send, receive, and manage pushes, devices, contacts, and subscriptions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pushBullet/latest
- **Category:** Communication / Team Messaging
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pushbullet.com
- **Vendor API docs:** https://docs.pushbullet.com/v8/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushBullet/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Info](actions/get-channel-info.md) | read | Finds channel details in Pushbullet by channel tag. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat](actions/create-chat.md) | create | Creates a new chat in Pushbullet. |
| [Delete Chat](actions/delete-chat.md) | delete | Deletes an existing chat from Pushbullet. |
| [List Chats](actions/list-chats.md) | read | Retrieves chats from your Pushbullet account. |
| [Update Chat](actions/update-chat.md) | update | Updates an existing chat in Pushbullet. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Create Device](actions/create-device.md) | create | Creates a new device in Pushbullet. |
| [Delete Device](actions/delete-device.md) | delete | Deletes an existing device from Pushbullet. |
| [List Devices](actions/list-devices.md) | read | Retrieves devices from your Pushbullet account. |
| [Update Device](actions/update-device.md) | update | Updates an existing device in Pushbullet. |

### Ephemeral

| Action | Operation | Description |
| --- | --- | --- |
| [Send Ephemeral](actions/send-ephemeral.md) | create | Sends an ephemeral message to the Pushbullet realtime stream. |

### Push

| Action | Operation | Description |
| --- | --- | --- |
| [Create Push](actions/create-push.md) | create | Creates a new push in Pushbullet. |
| [Delete All Pushes](actions/delete-all-pushes.md) | delete | Deletes all pushes from your Pushbullet account. |
| [Delete Push](actions/delete-push.md) | delete | Deletes an existing push from Pushbullet. |
| [List Pushes](actions/list-pushes.md) | read | Retrieves pushes from your Pushbullet account. |
| [Update Push](actions/update-push.md) | update | Updates an existing push in Pushbullet. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in Pushbullet. |
| [Delete Subscription](actions/delete-subscription.md) | delete | Deletes an existing subscription from Pushbullet. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from your Pushbullet account. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Upload Request](actions/create-upload-request.md) | create | Creates a file upload request in Pushbullet. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Pushbullet. |

