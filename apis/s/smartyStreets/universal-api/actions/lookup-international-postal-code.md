# Smarty-streets: Lookup International Postal Code

Retrieves international postal code details from Smarty-streets by postal code.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/lookup-international-postal-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smarty-streets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/lookup-international-postal-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "CAN",
    "postalCode": "T4B 5M7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/lookup-international-postal-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "CAN",
      "postalCode": "T4B 5M7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | yes | Country name or ISO country code. Default: `CAN`. Example: `CAN`. |
| `postalCode` | string | yes | Postal code to look up. Default: `T4B 5M7`. Example: `T4B 5M7`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Smarty-streets API returns.

## Native endpoint

Through the native Smarty-streets API, this operation is `GET https://international-postal-code.api.smarty.com/lookup` (base URL `https://us-street.api.smarty.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-international-postal-code.md) for the provider-specific parameters and requirements.

