# Google Cloud Pub/Sub: Get Schema

Retrieves a schema from Google Cloud Pub/Sub.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/get-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Cloud Pub/Sub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/get-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/get-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Required. The name of the schema to get. Format is `projects/{project}/schemas/{schema}`. |
| `view` | string | no | The set of fields to return in the response. If not set, returns a Schema with all fields filled out. Set to `BASIC` to omit the `definition`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "definition": "string",
      "name": "Ava Chen",
      "revisionCreateTime": "string",
      "revisionId": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `definition` | string |  |
| `name` | string |  |
| `revisionCreateTime` | string |  |
| `revisionId` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Google Cloud Pub/Sub API, this operation is `GET /v1/:name` (base URL `https://pubsub.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schema.md) for the provider-specific parameters and requirements.

