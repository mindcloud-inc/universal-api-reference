# Templated: Merge Renders

Merges existing renders together in Templated.

```
POST https://connect.mindcloud.co/v2/universal/apps/templated/actions/merge-renders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Templated `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/templated/actions/merge-renders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/templated/actions/merge-renders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<string> | yes | The render ids of the renders that will be merged. |
| `host` | boolean | no | When true, the merged PDF will be hosted and the response will include a URL. Default: `true`. |
| `urls[]` | array<string> | no | Optional array of PDF URLs to merge with the renders. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string |  |

## Native endpoint

Through the native Templated API, this operation is `POST /v1/render/merge` (base URL `https://api.templated.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/merge-renders.md) for the provider-specific parameters and requirements.

