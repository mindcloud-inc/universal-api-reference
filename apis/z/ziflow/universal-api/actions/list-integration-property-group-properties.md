# Ziflow: List Integration Property Group Properties

Retrieves integration property group properties from Ziflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-integration-property-group-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ziflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-integration-property-group-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "applicationKey": "string",
    "groupKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-integration-property-group-properties/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "applicationKey": "string",
      "groupKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `applicationKey` | string | yes | Integration application key. |
| `groupKey` | string | yes | Integration property group key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "key": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `key` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Ziflow API, this operation is `GET /integrations/:applicationKey/property-groups/:key/properties` (base URL `https://api.ziflow.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-integration-property-group-properties.md) for the provider-specific parameters and requirements.

