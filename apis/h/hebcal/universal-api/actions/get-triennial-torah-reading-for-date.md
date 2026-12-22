# Hebcal: Get Triennial Torah Reading for Date

Retrieves the triennial Torah reading for a date from Hebcal.

```
POST https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/get-triennial-torah-reading-for-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hebcal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/get-triennial-torah-reading-for-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/get-triennial-torah-reading-for-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | yes | Gregorian date in YYYY-MM-DD format. |
| `i` | string | no | Use Israel Torah reading schedule when enabled. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "items": [
        [
          {}
        ]
      ],
      "location": "string",
      "range": {
        "end": "2026-05-07T12:00:00.000Z",
        "start": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date |  |
| `items[]` | array<object> |  |
| `items[].date` | date |  |
| `items[].hdate` | string |  |
| `items[].name.en` | string |  |
| `items[].name.he` | string |  |
| `items[].parshaNum[]` | array<number> |  |
| `items[].summary` | string |  |
| `items[].type` | string |  |
| `items[].weekday.1.b` | string |  |
| `items[].weekday.1.e` | string |  |
| `items[].weekday.1.k` | string |  |
| `items[].weekday.1.v` | number |  |
| `items[].weekday.2.b` | string |  |
| `items[].weekday.2.e` | string |  |
| `items[].weekday.2.k` | string |  |
| `items[].weekday.2.v` | number |  |
| `items[].weekday.3.b` | string |  |
| `items[].weekday.3.e` | string |  |
| `items[].weekday.3.k` | string |  |
| `items[].weekday.3.v` | number |  |
| `location` | string |  |
| `range.end` | date |  |
| `range.start` | date |  |

## Native endpoint

Through the native Hebcal API, this operation is `GET /leyning` (base URL `https://www.hebcal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-triennial-torah-reading-for-date.md) for the provider-specific parameters and requirements.

