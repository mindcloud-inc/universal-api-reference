# ServiceTitan: Delete Invoice Item



```
DELETE https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/delete-invoice-item
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a ServiceTitan `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X DELETE "https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/delete-invoice-item?connectionId=$CONNECTION_ID&invoiceId=1&itemId=1" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "invoiceId": "1",
  "itemId": "1"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/delete-invoice-item?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoiceId` | number | yes | ServiceTitan invoice ID. |
| `itemId` | number | yes | ID of the item to remove from the invoice. ServiceTitan also returns success when the item no longer exists; re-read the invoice to confirm the removal. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Id` | number |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `DELETE accounting/v2/tenant/{{credentials.tenant}}/invoices/:invoiceId/items/:itemId` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-invoice-item.md) for the provider-specific parameters and requirements.

