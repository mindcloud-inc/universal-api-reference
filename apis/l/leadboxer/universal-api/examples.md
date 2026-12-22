# Leadboxer Universal API Examples

These examples use the MindCloud API key and Leadboxer connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Custom Tracking Domain

Retrieves custom tracking domains for a dataset in Leadboxer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadboxer/actions/get-custom-tracking-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadboxer/actions/get-custom-tracking-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datasetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Get Custom Tracking Domain action reference](actions/get-custom-tracking-domain.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/leadboxer/latest/actions/get-custom-tracking-domain).

## Add Custom Tracking Domain

Creates a custom tracking domain in Leadboxer and starts certificate generation.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadboxer/actions/add-custom-tracking-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ctd": "string",
    "datasetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadboxer/actions/add-custom-tracking-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ctd": "string",
      "datasetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Custom Tracking Domain action reference](actions/add-custom-tracking-domain.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/leadboxer/latest/actions/add-custom-tracking-domain).
