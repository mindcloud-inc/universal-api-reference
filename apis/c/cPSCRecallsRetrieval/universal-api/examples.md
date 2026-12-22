# CPSC Recalls Retrieval Universal API Examples

These examples use the MindCloud API key and CPSC Recalls Retrieval connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Recalls

Finds public product recalls in CPSC by search fields.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cPSCRecallsRetrieval/actions/search-recalls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cPSCRecallsRetrieval/actions/search-recalls/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "ConsumerContact": "string",
      "Description": "string",
      "Distributors": [
        {}
      ],
      "Hazards": [
        {}
      ],
      "Images": [
        {}
      ],
      "Importers": [
        {}
      ],
      "Inconjunctions": [
        {}
      ],
      "Injuries": [
        {}
      ],
      "LastPublishDate": "2026-05-07T12:00:00.000Z",
      "ManufacturerCountries": [
        {}
      ],
      "Manufacturers": [
        {}
      ],
      "Products": [
        {}
      ],
      "ProductUPCs": [
        {}
      ],
      "RecallDate": "2026-05-07T12:00:00.000Z",
      "RecallID": 1,
      "RecallNumber": "string",
      "Remedies": [
        {}
      ],
      "RemedyOptions": [
        {}
      ],
      "Retailers": [
        {}
      ],
      "SoldAtLabel": "string",
      "Title": "string",
      "URL": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Search Recalls action reference](actions/search-recalls.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cPSCRecallsRetrieval/latest/actions/search-recalls).
