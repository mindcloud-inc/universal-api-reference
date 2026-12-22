# Eledo: Get Template Schema

Retrieves a template schema from Eledo.

```
POST https://connect.mindcloud.co/v2/universal/apps/eledo/actions/get-template-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eledo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eledo/actions/get-template-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eledo/actions/get-template-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes |  |
| `templateVersion` | number | no |  |
| `schemaType` | string | no | Optional schema type. Eledo documents zapier as the available value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "schema": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `schema` | object | Template schema object returned by Eledo for the selected template. |

## Native endpoint

Through the native Eledo API, this operation is `GET /Schema/:template_id/:template_version` (base URL `https://eledo.online/api/RESTv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-schema.md) for the provider-specific parameters and requirements.

