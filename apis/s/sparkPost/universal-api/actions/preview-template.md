# SparkPost: Preview Template



```
POST https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/preview-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparkPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/preview-template/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/preview-template/run', {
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
| `id` | string | yes | Template identifier. |
| `substitutionData` | object | no | Data passed to the template engine while previewing. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "from": {},
      "html": "string",
      "subject": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `from` | object |  |
| `html` | string |  |
| `subject` | string |  |
| `text` | string |  |

## Native endpoint

Through the native SparkPost API, this operation is `POST /templates/:id/preview` (base URL `https://api.sparkpost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/preview-template.md) for the provider-specific parameters and requirements.

