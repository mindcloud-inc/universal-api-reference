# Smarty-streets: Extract US Addresses Aggressively

Extracts US addresses from text in Smarty-streets using aggressive matching.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/extract-us-addresses-aggressively/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smarty-streets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/extract-us-addresses-aggressively/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "There are addresses everywhere. 1 Santa Claus Ln North Pole AK 99705."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/extract-us-addresses-aggressively/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "There are addresses everywhere. 1 Santa Claus Ln North Pole AK 99705."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Text containing addresses to extract. Default: `There are addresses everywhere. 1 Santa Claus Ln North Pole AK 99705. Smarty can find them.`. Example: `There are addresses everywhere. 1 Santa Claus Ln North Pole AK 99705.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses` | array<object> |  |
| `meta` | object |  |

## Native endpoint

Through the native Smarty-streets API, this operation is `POST https://us-extract.api.smarty.com/` (base URL `https://us-street.api.smarty.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-us-addresses-aggressively.md) for the provider-specific parameters and requirements.

