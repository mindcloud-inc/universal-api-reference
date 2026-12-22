# Notificações Inteligentes Universal API Examples

These examples use the MindCloud API key and Notificações Inteligentes connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Integrations

Retrieves integrations from Notificações Inteligentes.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notificaesInteligentes/actions/list-integrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notificaesInteligentes/actions/list-integrations/run', {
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
      "data": [
        {}
      ],
      "links": {},
      "meta": {}
    }
  ],
  "meta": {}
}
```

See the full [List Integrations action reference](actions/list-integrations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/notificaesInteligentes/latest/actions/list-integrations).

## Create Integration

Creates a new integration in Notificações Inteligentes.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notificaesInteligentes/actions/create-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "platform": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notificaesInteligentes/actions/create-integration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "platform": "string"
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
      "data": {}
    }
  ],
  "meta": {}
}
```

See the full [Create Integration action reference](actions/create-integration.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/notificaesInteligentes/latest/actions/create-integration).
