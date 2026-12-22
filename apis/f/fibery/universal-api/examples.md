# Fibery Universal API Examples

These examples use the MindCloud API key and Fibery connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Schema

Retrieves a schema from Fibery.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fibery/actions/get-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fibery/actions/get-schema/run', {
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
      "result": {
        "fibery/id": "string",
        "fibery/meta": {
          "fibery/rel-version": "string",
          "fibery/version": "string"
        },
        "fibery/types": [
          {
            "fibery/deleted?": true,
            "fibery/fields": [
              {
                "fibery/deleted?": true,
                "fibery/id": "string",
                "fibery/meta": {
                  "fibery/id?": true,
                  "fibery/readonly?": true,
                  "fibery/required?": true,
                  "fibery/secured?": true
                },
                "fibery/name": "Ava Chen",
                "fibery/type": "string"
              }
            ],
            "fibery/id": "string",
            "fibery/meta": {
              "fibery/domain?": true,
              "fibery/platform?": true,
              "fibery/primitive?": true,
              "fibery/secured?": true,
              "ui/color": "string"
            },
            "fibery/name": "Ava Chen"
          }
        ],
        "fibery/version": 1
      },
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Get Schema action reference](actions/get-schema.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fibery/latest/actions/get-schema).

## Add Collection Items

Adds collection items to an entity in Fibery.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fibery/actions/add-collection-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "string",
    "field": "string",
    "entity": {},
    "items[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fibery/actions/add-collection-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "string",
      "field": "string",
      "entity": {},
      "items[]": [{}]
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
      "result": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Add Collection Items action reference](actions/add-collection-items.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fibery/latest/actions/add-collection-items).
