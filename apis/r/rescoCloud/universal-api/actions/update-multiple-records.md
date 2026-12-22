# Resco Cloud: Update Multiple Records

Updates multiple records in Resco Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/rescoCloud/actions/update-multiple-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Resco Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rescoCloud/actions/update-multiple-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rawBody": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rescoCloud/actions/update-multiple-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "rawBody": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rawBody` | string | yes | XML Entities body for the Resco UpdateMultiple request. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `create` | boolean | no | When true, Resco creates records that do not already exist. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Resco Cloud API returns.

## Native endpoint

Through the native Resco Cloud API, this operation is `POST /UpdateMultiple` (base URL `https://{{credentials.organization}}.app.resco.net/rest/v1/data`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-multiple-records.md) for the provider-specific parameters and requirements.

