# InflatableOffice: List Rentals For Quote Page / Brand

Retrieves rentals for a quote page brand from InflatableOffice.

```
POST https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-rentals-for-quote-page-brand/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InflatableOffice `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-rentals-for-quote-page-brand/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageName": "Demo Rentals LLC"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-rentals-for-quote-page-brand/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageName": "Demo Rentals LLC"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageName` | string | yes | Quote page or brand group name from the page templates. Example: `Demo Rentals LLC`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Active": "string",
      "description": "string",
      "href": "string",
      "id": "string",
      "imageloc": "string",
      "imagelocbig": "string",
      "Is Option": "string",
      "Packing List": "string",
      "ridename": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Active` | string |  |
| `description` | string |  |
| `href` | string |  |
| `id` | string |  |
| `imageloc` | string |  |
| `imagelocbig` | string |  |
| `Is Option` | string |  |
| `Packing List` | string |  |
| `ridename` | string |  |

## Native endpoint

Through the native InflatableOffice API, this operation is `GET /rentals` (base URL `https://rental.software/api6`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-rentals-for-quote-page-brand.md) for the provider-specific parameters and requirements.

