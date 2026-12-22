# Audome: Get Client Project



```
POST https://connect.mindcloud.co/v2/universal/apps/audome/actions/get-client-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Audome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/audome/actions/get-client-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "ee18cc30-2f6f-11f1-a641-dbdcc39885eb"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/audome/actions/get-client-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "ee18cc30-2f6f-11f1-a641-dbdcc39885eb"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | UUID of the client project to fetch. Example: `ee18cc30-2f6f-11f1-a641-dbdcc39885eb`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Audome API returns.

## Native endpoint

Through the native Audome API, this operation is `GET /client-projects/:uuid` (base URL `https://app.audome.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client-project.md) for the provider-specific parameters and requirements.

