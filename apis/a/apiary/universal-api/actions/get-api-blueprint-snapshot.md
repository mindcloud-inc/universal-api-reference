# Apiary: Get API Blueprint Snapshot



```
POST https://connect.mindcloud.co/v2/universal/apps/apiary/actions/get-api-blueprint-snapshot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apiary `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apiary/actions/get-api-blueprint-snapshot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "apiName": "mindcloudapp"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apiary/actions/get-api-blueprint-snapshot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "apiName": "mindcloudapp"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `apiName` | string | yes | Select the Apiary API subdomain to fetch the blueprint snapshot for. Example: `mindcloudapp`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Apiary API returns.

## Native endpoint

Through the native Apiary API, this operation is `GET https://jsapi.apiary.io/apis/{{apiName}}/blueprint` (base URL `https://api.apiary.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-blueprint-snapshot.md) for the provider-specific parameters and requirements.

