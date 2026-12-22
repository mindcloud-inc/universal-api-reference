# WellTraq: List Forms By Effective Date

Retrieves forms from WellTraq by effective date.

```
POST https://connect.mindcloud.co/v2/universal/apps/wellTraq/actions/list-forms-by-effective-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WellTraq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wellTraq/actions/list-forms-by-effective-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wellTraq/actions/list-forms-by-effective-date/run', {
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
      "assetId": "string",
      "effectiveDate": "2026-05-07T12:00:00.000Z",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assetId` | string |  |
| `effectiveDate` | date |  |
| `id` | string |  |

## Native endpoint

Through the native WellTraq API, this operation is `GET /Forms/ByEffectiveDate` (base URL `https://welltraq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-forms-by-effective-date.md) for the provider-specific parameters and requirements.

