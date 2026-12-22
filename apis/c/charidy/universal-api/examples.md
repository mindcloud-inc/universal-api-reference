# Charidy Universal API Examples

These examples use the MindCloud API key and Charidy connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Campaign

Retrieves a campaign from Charidy.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/charidy/actions/get-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "96"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/charidy/actions/get-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "96"
    }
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
      "attributes": {
        "campaignId": 1,
        "campaignImage": "string",
        "category": "string",
        "currency": "string",
        "currencySign": "string",
        "endDate": "2026-05-07T12:00:00.000Z",
        "mode": 1,
        "shortDescription": "string",
        "shortLink": "https://example.com",
        "startDate": "2026-05-07T12:00:00.000Z",
        "theme": "string",
        "title": "string"
      },
      "id": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Campaign action reference](actions/get-campaign.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/charidy/latest/actions/get-campaign).
