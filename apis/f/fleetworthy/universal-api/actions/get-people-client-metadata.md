# Fleetworthy: Get People Client Metadata



```
POST https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/get-people-client-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fleetworthy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/get-people-client-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientIdOrDisplayId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/get-people-client-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientIdOrDisplayId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientIdOrDisplayId` | string | yes | The Fleetworthy client UUID or display identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documentTypes": {},
      "jobClasses": [
        {}
      ],
      "locations": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documentTypes` | object | Client document types, including regulated document types. |
| `jobClasses` | array<object> | Fleetworthy job classes and required-document configuration. |
| `locations` | array<object> | Fleetworthy client locations. |

## Native endpoint

Through the native Fleetworthy API, this operation is `GET /people/client-metadata/:clientIdOrDisplayId` (base URL `https://apis.fleetworthy.com/compliance-api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-people-client-metadata.md) for the provider-specific parameters and requirements.

