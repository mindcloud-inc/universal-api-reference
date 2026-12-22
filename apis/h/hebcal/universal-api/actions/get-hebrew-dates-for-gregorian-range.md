# Hebcal: Get Hebrew Dates for Gregorian Range

Retrieves Hebrew dates for a Gregorian date range in Hebcal.

```
POST https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/get-hebrew-dates-for-gregorian-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hebcal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/get-hebrew-dates-for-gregorian-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start": "string",
    "end": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/get-hebrew-dates-for-gregorian-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "start": "string",
      "end": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | string | yes | Gregorian start date in YYYY-MM-DD format. |
| `end` | string | yes | Gregorian end date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end": "2026-05-07T12:00:00.000Z",
      "hdates": [
        [
          {}
        ]
      ],
      "start": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | date |  |
| `hdates[]` | array<object> |  |
| `hdates[].events[]` | array<string> |  |
| `hdates[].hd` | number |  |
| `hdates[].hebrew` | string |  |
| `hdates[].heDateParts.d` | string |  |
| `hdates[].heDateParts.m` | string |  |
| `hdates[].heDateParts.y` | string |  |
| `hdates[].hm` | string |  |
| `hdates[].hy` | number |  |
| `start` | date |  |

## Native endpoint

Through the native Hebcal API, this operation is `GET /converter` (base URL `https://www.hebcal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-hebrew-dates-for-gregorian-range.md) for the provider-specific parameters and requirements.

