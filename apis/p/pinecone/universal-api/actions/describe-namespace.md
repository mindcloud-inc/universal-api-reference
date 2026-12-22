# Pinecone: Describe Namespace

Retrieves details for a namespace from Pinecone.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-namespace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-namespace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "namespace": "mc-stage3-ns-example"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/describe-namespace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "namespace": "mc-stage3-ns-example"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `namespace` | string | yes | The name of the namespace. Example: `mc-stage3-ns-example`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "record_count": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string |  |
| `record_count` | string |  |

## Native endpoint

Through the native Pinecone API, this operation is `GET {{credentials.indexHost}}/namespaces/:namespace` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-namespace.md) for the provider-specific parameters and requirements.

