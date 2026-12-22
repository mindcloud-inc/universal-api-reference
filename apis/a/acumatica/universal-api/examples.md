# Acumatica Universal API Examples

These examples use the MindCloud API key and Acumatica connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Acumatica Endpoints

Retrieve the Acumatica ERP Endpoints and the build version.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-acumatica-erp-endpoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "unusedParam": "endpoints"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-acumatica-erp-endpoints/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "unusedParam": "endpoints"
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
      "endpoints": [
        {
          "href": "string",
          "name": "Ava Chen",
          "version": "string"
        }
      ],
      "version": {
        "acumaticaBuildVersion": "string",
        "databaseVersion": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [List Acumatica Endpoints action reference](actions/get-acumatica-erp-endpoints.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/acumatica/latest/actions/get-acumatica-erp-endpoints).

## Activate Project

Make an existing Acumatica project active by setting Hold to false.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/activate-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId.value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/activate-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId.value": "string"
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

See the full [Activate Project action reference](actions/activate-project.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/acumatica/latest/actions/activate-project).
