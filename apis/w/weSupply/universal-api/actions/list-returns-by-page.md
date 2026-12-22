# WeSupply: List Returns By Page

Retrieves a page of returns from WeSupply.

```
POST https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/list-returns-by-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeSupply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/list-returns-by-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/list-returns-by-page/run', {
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
| `page` | string | no | Page number for paginated return listings. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CreatedAt": "string",
      "Reference": "string",
      "RefundCost": 1,
      "State": "string",
      "UpdatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CreatedAt` | string |  |
| `Reference` | string |  |
| `RefundCost` | number |  |
| `State` | string |  |
| `UpdatedAt` | string |  |

## Native endpoint

Through the native WeSupply API, this operation is `GET /returns` (base URL `https://{{credentials.subdomain}}.labs.wesupply.xyz/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-returns-by-page.md) for the provider-specific parameters and requirements.

