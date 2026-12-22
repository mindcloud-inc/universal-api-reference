# Umbler Talk: Get Channel

Retrieves a channel from Umbler Talk.

```
POST https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Umbler Talk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "organizationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/umblerTalk/actions/get-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "organizationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The channel ID. |
| `organizationId` | string | yes | The organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_t": "string",
      "channelType": "string",
      "createdAtUTC": "2026-05-07T12:00:00.000Z",
      "displayName": "Ava Chen",
      "groupIds": [
        "string"
      ],
      "id": "string",
      "organization": {},
      "phoneNumber": "string",
      "pictureUrl": "https://example.com",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_t` | string |  |
| `channelType` | string |  |
| `createdAtUTC` | date |  |
| `displayName` | string |  |
| `groupIds` | array<string> |  |
| `id` | string |  |
| `organization` | object |  |
| `phoneNumber` | string |  |
| `pictureUrl` | string |  |
| `state` | string |  |

## Native endpoint

Through the native Umbler Talk API, this operation is `GET /v1/channels/[:id]/` (base URL `https://app-utalk.umbler.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-channel.md) for the provider-specific parameters and requirements.

