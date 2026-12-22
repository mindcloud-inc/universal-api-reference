# UK Bank Holidays: List Bank Holidays

Retrieves UK bank holiday dates from UK Bank Holidays.

```
POST https://connect.mindcloud.co/v2/universal/apps/uKBankHolidays/actions/list-bank-holidays/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UK Bank Holidays `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uKBankHolidays/actions/list-bank-holidays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uKBankHolidays/actions/list-bank-holidays/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "bunting": true,
      "date": "string",
      "division": "string",
      "notes": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bunting` | boolean |  |
| `date` | string |  |
| `division` | string |  |
| `notes` | string |  |
| `title` | string |  |

## Native endpoint

Through the native UK Bank Holidays API, this operation is `GET /bank-holidays.json` (base URL `https://www.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bank-holidays.md) for the provider-specific parameters and requirements.

