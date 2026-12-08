# Xcelerator: Get Invoices



```
GET https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-invoices
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Xcelerator `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-invoices?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0'
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-invoices?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "batchId": 1,
      "invoiceId": 1,
      "timeStamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchId` | number |  |
| `invoiceId` | number |  |
| `timeStamp` | date |  |

## Native endpoint

Through the native Xcelerator API, this operation is `GET v1/Invoice/GetInvoices` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-invoices.md) for the provider-specific parameters and requirements.

