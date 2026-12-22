# LinkTwin: Create Branded Domain

Creates a new branded domain in LinkTwin.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkTwin/actions/create-branded-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkTwin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkTwin/actions/create-branded-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "https://brand-temp-linktwin.example"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkTwin/actions/create-branded-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "https://brand-temp-linktwin.example"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Example: `https://brand-temp-linktwin.example`. |
| `redirectroot` | string | no | Example: `https://brand-temp-linktwin.example/home`. |
| `redirect404` | string | no | Example: `https://brand-temp-linktwin.example/404`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LinkTwin API returns.

## Native endpoint

Through the native LinkTwin API, this operation is `POST /domain/add` (base URL `https://linktw.in/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-branded-domain.md) for the provider-specific parameters and requirements.

