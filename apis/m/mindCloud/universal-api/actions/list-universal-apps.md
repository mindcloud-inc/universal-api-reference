# MindCloud: List Universal Apps



```
POST https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-universal-apps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MindCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-universal-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-universal-apps/run', {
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
| `actionQ` | string | no | Optional Action Query query parameter documented by the MindCloud v2 API. |
| `fields` | string | no | Optional Fields query parameter documented by the MindCloud v2 API. |
| `limit` | number | no | Optional Limit query parameter documented by the MindCloud v2 API. |
| `offset` | number | no | Optional Offset query parameter documented by the MindCloud v2 API. |
| `q` | string | no | Optional Search Query query parameter documented by the MindCloud v2 API. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Returned records. |
| `success` | boolean | Whether the request succeeded. |

## Native endpoint

Through the native MindCloud API, this operation is `GET /v2/universal/apps` (base URL `https://connect.mindcloud.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-universal-apps.md) for the provider-specific parameters and requirements.

