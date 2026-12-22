# Smarty-streets: Validate US Address With Project USA Format

Retrieves a validated US address from Smarty-streets in Project USA format.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/validate-us-address-with-project-usa-format/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smarty-streets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/validate-us-address-with-project-usa-format/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "street": "1 Santa Claus Ln, North Pole, AK"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/validate-us-address-with-project-usa-format/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "street": "1 Santa Claus Ln, North Pole, AK"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `street` | string | yes | Address text to verify. Default: `1 Santa Claus Ln, North Pole, AK`. Example: `1 Santa Claus Ln, North Pole, AK`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Smarty-streets API returns.

## Native endpoint

Through the native Smarty-streets API, this operation is `GET https://us-street.api.smarty.com/street-address` (base URL `https://us-street.api.smarty.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-us-address-with-project-usa-format.md) for the provider-specific parameters and requirements.

