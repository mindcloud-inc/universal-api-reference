# Hebcal: Get Gregorian Dates for Hebrew Range

Retrieves Gregorian dates for a Hebrew date range in Hebcal.

```
POST https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/get-gregorian-dates-for-hebrew-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hebcal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/get-gregorian-dates-for-hebrew-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hy": "string",
    "hm": "string",
    "hd": "string",
    "ndays": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/get-gregorian-dates-for-hebrew-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hy": "string",
      "hm": "string",
      "hd": "string",
      "ndays": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hy` | string | yes | Hebrew year. |
| `hm` | string | yes | Hebrew month name. |
| `hd` | string | yes | Hebrew day of month. |
| `ndays` | string | yes | Number of days to calculate. |
| `strict` | string | no | Return an error for invalid dates when enabled. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Hebcal API returns.

## Native endpoint

Through the native Hebcal API, this operation is `GET /converter` (base URL `https://www.hebcal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-gregorian-dates-for-hebrew-range.md) for the provider-specific parameters and requirements.

