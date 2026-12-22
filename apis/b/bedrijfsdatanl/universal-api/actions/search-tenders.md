# Bedrijfsdata.nl: Search Tenders



```
POST https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/search-tenders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bedrijfsdata.nl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/search-tenders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/search-tenders/run', {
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
| `q` | string | no | Tender search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsUsed": 1,
      "creditsUsedMonth": 1,
      "found": 1,
      "monthlyCredits": 1,
      "product": "string",
      "status": "string",
      "tender": [
        {
          "bt5071Lot": "string",
          "bt5071Procedure": "string",
          "bt5141Lot": "string",
          "bt5141Procedure": "string",
          "buyer": "string",
          "buyerCountry": "string",
          "contractNature": "string",
          "html": "string",
          "id": "string",
          "link": "https://example.com",
          "noticeType": "string",
          "officialLanguage": "string",
          "pdf": "string",
          "placeOfPerformance": "string",
          "procedureType": "string",
          "publicationDate": "2026-05-07T12:00:00.000Z",
          "title": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsUsed` | number |  |
| `creditsUsedMonth` | number |  |
| `found` | number |  |
| `monthlyCredits` | number |  |
| `product` | string |  |
| `status` | string |  |
| `tender[].bt5071Lot` | string |  |
| `tender[].bt5071Procedure` | string |  |
| `tender[].bt5141Lot` | string |  |
| `tender[].bt5141Procedure` | string |  |
| `tender[].buyer` | string |  |
| `tender[].buyerCountry` | string |  |
| `tender[].contractNature` | string |  |
| `tender[].html` | string |  |
| `tender[].id` | string |  |
| `tender[].link` | string |  |
| `tender[].noticeType` | string |  |
| `tender[].officialLanguage` | string |  |
| `tender[].pdf` | string |  |
| `tender[].placeOfPerformance` | string |  |
| `tender[].procedureType` | string |  |
| `tender[].publicationDate` | date |  |
| `tender[].title` | string |  |

## Native endpoint

Through the native Bedrijfsdata.nl API, this operation is `GET /tender` (base URL `https://fapi.bedrijfsdata.nl/v1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-tenders.md) for the provider-specific parameters and requirements.

