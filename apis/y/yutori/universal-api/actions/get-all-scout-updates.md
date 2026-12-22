# Yutori: Get All Scout Updates

Retrieves updates across all Yutori scouts.

```
POST https://connect.mindcloud.co/v2/universal/apps/yutori/actions/get-all-scout-updates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yutori `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yutori/actions/get-all-scout-updates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startTime": "string",
    "endTime": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yutori/actions/get-all-scout-updates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startTime": "string",
      "endTime": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startTime` | string | yes |  |
| `endTime` | string | yes |  |
| `pageSize` | number | no |  |
| `cursor` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Yutori API returns.

## Native endpoint

Through the native Yutori API, this operation is `GET /v1/scouting/updates` (base URL `https://api.yutori.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-scout-updates.md) for the provider-specific parameters and requirements.

