# WeSupply: Delete Customer Data

Deletes customer data from WeSupply.

```
POST https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/delete-customer-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeSupply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/delete-customer-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/delete-customer-data/run', {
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
| `customerEmail` | string | no | The customer email address whose data should be deleted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "sucess": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `sucess` | boolean | Documented WeSupply success flag returned by the GDPR delete endpoint. |

## Native endpoint

Through the native WeSupply API, this operation is `POST /gdpr/delete` (base URL `https://{{credentials.subdomain}}.labs.wesupply.xyz/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-customer-data.md) for the provider-specific parameters and requirements.

