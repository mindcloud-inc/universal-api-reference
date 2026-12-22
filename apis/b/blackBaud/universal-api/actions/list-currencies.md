# BlackBaud: List Currencies



```
POST https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/list-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlackBaud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/list-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/list-currencies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeInactive` | boolean | no | Include inactive currencies. Example: `false`. |
| `limit` | number | no | Maximum number of currencies to return. Example: `100`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionKey` | string | no | Paging session key returned by Blackbaud for multi-page reads. |
| `infinitySession` | string | no | Blackbaud Infinity session identifier when required by the endpoint. |
| `moreRowsRangeKey` | string | no | Blackbaud cursor-like range key for additional rows. |
| `startRowIndex` | number | no | Row index to start returning results from. Example: `0`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BlackBaud API returns.

## Native endpoint

Through the native BlackBaud API, this operation is `GET alt-adnmg/currencies/list` (base URL `https://api.sky.blackbaud.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-currencies.md) for the provider-specific parameters and requirements.

