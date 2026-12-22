# Nationalize_io Universal API Examples

These examples use the MindCloud API key and Nationalize_io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Predict Nationality by Name

Retrieves nationality predictions from Nationalize.io for one name.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalizeIo/actions/predict-nationality-by-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "johnson"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nationalizeIo/actions/predict-nationality-by-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "johnson"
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
      "count": 1,
      "country": [
        {
          "countryId": "string",
          "probability": 1
        }
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Predict Nationality by Name action reference](actions/predict-nationality-by-name.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nationalizeIo/latest/actions/predict-nationality-by-name).
