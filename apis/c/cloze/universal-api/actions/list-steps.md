# Cloze: List Steps

Retrieves steps from Cloze.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloze/actions/list-steps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloze/actions/list-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloze/actions/list-steps/run', {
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
| `segment` | string | no | Project segment filter for steps. |
| `stage` | string | no | Project stage filter for steps. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorcode": 1,
      "segments": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorcode` | number | Error code. 0 means success. |
| `segments` | object | Steps grouped by segment key. |

## Native endpoint

Through the native Cloze API, this operation is `GET /v1/user/steps` (base URL `https://api.cloze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-steps.md) for the provider-specific parameters and requirements.

