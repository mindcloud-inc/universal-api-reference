# Pipedream Utils: Helper Functions - Format ISO8601 Date/Time for Google Sheets

Formats ISO 8601 values for Google Sheets in Pipedream Utils.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/format-iso8601-datetime/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedream Utils `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/format-iso8601-datetime/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "iso8601": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/format-iso8601-datetime/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "iso8601": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `iso8601` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "date_time": "string",
      "time": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `date_time` | string |  |
| `time` | string |  |

## Native endpoint

Through the native Pipedream Utils API, this operation is `GET` (base URL `https://pipedream.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/format-iso8601-datetime.md) for the provider-specific parameters and requirements.

