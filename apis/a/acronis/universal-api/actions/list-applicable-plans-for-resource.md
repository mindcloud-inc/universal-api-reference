# Acronis: List Applicable Plans For Resource

Retrieves protection plans applicable to a resource in Acronis.

```
POST https://connect.mindcloud.co/v2/universal/apps/acronis/actions/list-applicable-plans-for-resource/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acronis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acronis/actions/list-applicable-plans-for-resource/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "applicableToContextId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acronis/actions/list-applicable-plans-for-resource/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "applicableToContextId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `applicableToContextId` | string | yes | Resource ID used to find applicable protection plans. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeAppliedContext` | boolean | no | When true, include applied context details in the response. Default: `true`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Acronis API returns.

## Native endpoint

Through the native Acronis API, this operation is `GET /api/policy_management/v4/policies` (base URL `{{credentials.dataCenterUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-applicable-plans-for-resource.md) for the provider-specific parameters and requirements.

