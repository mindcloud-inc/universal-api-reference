# Plasmic: Query Draft Items

Retrieves draft items from Plasmic CMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/plasmic/actions/query-draft-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Plasmic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plasmic/actions/query-draft-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plasmic/actions/query-draft-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelId` | string | yes | The Plasmic CMS model identifier to query in draft mode. |
| `q` | string | no | A JSON-encoded Plasmic query object used to constrain draft rows. |
| `locale` | string | no | Optional locale tag such as ar-JO. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rows": [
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
| `rows` | array<object> | The queried Plasmic CMS draft rows. |

## Native endpoint

Through the native Plasmic API, this operation is `GET /databases/{{credentials.cmsId}}/tables/:modelId/query` (base URL `https://data.plasmic.app/api/v1/cms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-draft-items.md) for the provider-specific parameters and requirements.

