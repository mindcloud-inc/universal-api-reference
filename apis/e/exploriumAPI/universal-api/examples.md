# Explorium Universal API Examples

These examples use the MindCloud API key and Explorium connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Active Credits Summary

Retrieves active credits summary from Explorium API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exploriumAPI/actions/get-active-credits-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exploriumAPI/actions/get-active-credits-summary/run', {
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
      "allocatedCredits": 1,
      "remainingCredits": 1,
      "responseContext": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Active Credits Summary action reference](actions/get-active-credits-summary.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/exploriumAPI/latest/actions/get-active-credits-summary).

## Add Businesses Enrollments

Adds business event enrollments in Explorium API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exploriumAPI/actions/add-businesses-enrollments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "business_ids[]": [
      "string"
    ],
    "enrollment_key": "string",
    "event_types[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exploriumAPI/actions/add-businesses-enrollments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "business_ids[]": ["string"],
      "enrollment_key": "string",
      "event_types[]": ["string"]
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
      "responseContext": {}
    }
  ],
  "meta": {}
}
```

See the full [Add Businesses Enrollments action reference](actions/add-businesses-enrollments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/exploriumAPI/latest/actions/add-businesses-enrollments).
