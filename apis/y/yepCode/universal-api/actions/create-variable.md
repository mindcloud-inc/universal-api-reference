# YepCode: Create variable

Creates a new variable in YepCode.

```
POST https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/create-variable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YepCode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/create-variable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/create-variable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | no | Variable key or name. |
| `value` | string | no | Variable value. |
| `isSensitive` | boolean | no | Whether the variable value should be treated as sensitive. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "id": "string",
      "isSensitive": true,
      "key": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Timestamp when the variable was created |
| `createdBy` | string | Username of the user who created the variable |
| `id` | string | Unique identifier (UUID) of the team variable |
| `isSensitive` | boolean | Whether the variable is marked as sensitive |
| `key` | string | Variable key used in processes |
| `value` | string | Variable value |

## Native endpoint

Through the native YepCode API, this operation is `POST /variables` (base URL `https://cloud.yepcode.io/api/{{credentials.team}}/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-variable.md) for the provider-specific parameters and requirements.

