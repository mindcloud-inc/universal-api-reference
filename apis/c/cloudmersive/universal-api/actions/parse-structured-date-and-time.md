# Cloudmersive: Parse Structured Date and Time

Parses a structured date and time in Cloudmersive.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/parse-structured-date-and-time/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/parse-structured-date-and-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/parse-structured-date-and-time/run', {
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
| `CountryCode` | string | no | Optional country code used to optimize date parsing. |
| `RawDateTimeInput` | string | no | Standardized date-time string to parse. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "day": 1,
      "dayOfWeek": "string",
      "hour": 1,
      "minute": 1,
      "month": 1,
      "parsedDateResult": "2026-05-07T12:00:00.000Z",
      "second": 1,
      "successful": true,
      "year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `day` | number |  |
| `dayOfWeek` | string |  |
| `hour` | number |  |
| `minute` | number |  |
| `month` | number |  |
| `parsedDateResult` | date |  |
| `second` | number |  |
| `successful` | boolean |  |
| `year` | number |  |

## Native endpoint

Through the native Cloudmersive API, this operation is `POST /validate/date-time/parse/date-time/structured` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-structured-date-and-time.md) for the provider-specific parameters and requirements.

