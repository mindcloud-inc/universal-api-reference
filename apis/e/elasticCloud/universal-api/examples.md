# Elastic Cloud Universal API Examples

These examples use the MindCloud API key and Elastic Cloud connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Deployments

Retrieves deployments from Elastic Cloud.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/list-deployments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/list-deployments/run', {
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
      "deployments": [
        {
          "id": "string",
          "metadata": {
            "hidden": true,
            "organizationId": "string",
            "systemOwned": true
          },
          "name": "Ava Chen",
          "resources": [
            {
              "cloudId": "string",
              "elasticsearchClusterRefId": "string",
              "id": "string",
              "kind": "string",
              "refId": "string",
              "region": "string"
            }
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Deployments action reference](actions/list-deployments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/elasticCloud/latest/actions/list-deployments).

## Create Deployment

Creates a new deployment in Elastic Cloud.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/create-deployment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "body": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/create-deployment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "body": {}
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

See the full [Create Deployment action reference](actions/create-deployment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/elasticCloud/latest/actions/create-deployment).
