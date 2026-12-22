# Scale: Get Autoeval Model Version Config Statuses



```
POST https://connect.mindcloud.co/v2/universal/apps/scale/actions/get-autoeval-model-version-config-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scale/actions/get-autoeval-model-version-config-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scale/actions/get-autoeval-model-version-config-statuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The model version config identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "statuses": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `statuses` | array<object> | Array of status objects. |

## Native endpoint

Through the native Scale API, this operation is `GET /v2/autoevals/model_version_configs/{id}/statuses` (base URL `https://api.scale.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-autoeval-model-version-config-statuses.md) for the provider-specific parameters and requirements.

