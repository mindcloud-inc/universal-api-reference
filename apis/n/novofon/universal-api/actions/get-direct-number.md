# Novofon: Get Direct Number

Retrieves a direct number from Novofon.

```
POST https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-direct-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Novofon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-direct-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "number": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/novofon/actions/get-direct-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "number": "string",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `number` | string | yes | Purchased direct number to inspect. |
| `type` | string | yes | Number type. Docs say `revenue` for free Moscow 495 numbers and `common` for regular numbers. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Novofon API returns.

## Native endpoint

Through the native Novofon API, this operation is `GET /v1/direct_numbers/number/` (base URL `https://api.novofon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-direct-number.md) for the provider-specific parameters and requirements.

