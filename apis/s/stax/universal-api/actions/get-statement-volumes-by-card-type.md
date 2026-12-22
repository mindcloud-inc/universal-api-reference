# Stax: Get Statement Volumes by Card Type

Retrieves statement volumes by card type from Stax.

```
POST https://connect.mindcloud.co/v2/universal/apps/stax/actions/get-statement-volumes-by-card-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stax `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stax/actions/get-statement-volumes-by-card-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stax/actions/get-statement-volumes-by-card-type/run', {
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
| `endDate` | string | no | Report interval end date |
| `startDate` | string | no | Report interval start date |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "cardType": "string",
      "count": 1,
      "date": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number | Processed volume for the card type row. |
| `cardType` | string | Card type label reported by Stax. |
| `count` | number | Number of transactions for the card type row. |
| `date` | string | Statement date represented by the row. |

## Native endpoint

Through the native Stax API, this operation is `GET /query/statement/v3/volumes/card-type` (base URL `https://apiprod.fattlabs.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-statement-volumes-by-card-type.md) for the provider-specific parameters and requirements.

