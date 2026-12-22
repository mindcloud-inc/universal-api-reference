# Transloadit: Retrieve a month's bill

Retrieves a monthly bill from Transloadit.

```
POST https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/retrieve-months-bill/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transloadit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/retrieve-months-bill/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "billDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transloadit/actions/retrieve-months-bill/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "billDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `billDate` | string | yes | The monthly bill to retrieve in YYYY-MM format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "month": "string",
      "ok": "string",
      "plan": {},
      "total": 1,
      "used_gb": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `month` | string | Billing month in YYYY-MM format. |
| `ok` | string | Status code returned by Transloadit for bill retrieval. |
| `plan` | object | Plan metadata associated with the monthly bill. |
| `total` | number | Final billed amount for the month. |
| `used_gb` | number | Bandwidth or storage usage counted for the bill. |

## Native endpoint

Through the native Transloadit API, this operation is `GET /bill/:billDate` (base URL `https://api2.transloadit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-months-bill.md) for the provider-specific parameters and requirements.

