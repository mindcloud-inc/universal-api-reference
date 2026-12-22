# Smarty-streets: Verify International Address

Retrieves international address verification details from Smarty-streets.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/verify-international-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smarty-streets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/verify-international-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "Brazil",
    "freeform": "Rua Padre Antonio D'\''Angelo 121 Sao Paulo 02516-040 SP"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/verify-international-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "Brazil",
      "freeform": "Rua Padre Antonio D'Angelo 121 Sao Paulo 02516-040 SP"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | yes | Country name or ISO country code. Default: `Brazil`. Example: `Brazil`. |
| `freeform` | string | yes | Entire address minus the country. Default: `Rua Padre Antonio D'Angelo 121 Sao Paulo 02516-040 SP`. Example: `Rua Padre Antonio D'Angelo 121 Sao Paulo 02516-040 SP`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Smarty-streets API returns.

## Native endpoint

Through the native Smarty-streets API, this operation is `GET https://international-street.api.smarty.com/verify` (base URL `https://us-street.api.smarty.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-international-address.md) for the provider-specific parameters and requirements.

