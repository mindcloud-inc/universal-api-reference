# vionvi CRM: Count Contracts

Retrieves the contract count from vionvi CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/vionviCRM/actions/count-contracts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a vionvi CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vionviCRM/actions/count-contracts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vionviCRM/actions/count-contracts/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | number | Total contract count returned by the API. |

## Native endpoint

Through the native vionvi CRM API, this operation is `GET /contract/count` (base URL `https://280-crm-api.vionvi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-contracts.md) for the provider-specific parameters and requirements.

