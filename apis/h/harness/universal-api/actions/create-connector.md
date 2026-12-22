# Harness: Create Connector

Creates a new connector in Harness.

```
POST https://connect.mindcloud.co/v2/universal/apps/harness/actions/create-connector/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harness `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harness/actions/create-connector/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connector.identifier": "string",
    "connector.name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harness/actions/create-connector/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connector.identifier": "string",
      "connector.name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `connector.description` | string | no | Connector description. |
| `connector.identifier` | string | yes | Connector identifier. |
| `connector.name` | string | yes | Connector display name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connector": {},
      "createdAt": 1,
      "lastModifiedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connector` | object | Created connector payload. |
| `createdAt` | number | Connector creation timestamp in milliseconds. |
| `lastModifiedAt` | number | Connector update timestamp in milliseconds. |

## Native endpoint

Through the native Harness API, this operation is `POST /ng/api/connectors` (base URL `https://app.harness.io/gateway`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-connector.md) for the provider-specific parameters and requirements.

