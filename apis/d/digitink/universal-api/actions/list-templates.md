# Digit.ink: List Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/digitink/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digit.ink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitink/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "credentialType",
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitink/actions/list-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "credentialType",
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | list | yes | Digit.ink template filter key. One of: `credentialType`, `name`, `templateUuid`. |
| `value` | string | yes | Digit.ink template filter value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credentialType": "string",
      "name": "Ava Chen",
      "templateStoragePath": "string",
      "thumbnailUrl": "https://example.com",
      "timeLastSaved": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credentialType` | string |  |
| `name` | string |  |
| `templateStoragePath` | string |  |
| `thumbnailUrl` | string |  |
| `timeLastSaved` | date |  |

## Native endpoint

Through the native Digit.ink API, this operation is `GET /templates` (base URL `https://app.digit.ink/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

