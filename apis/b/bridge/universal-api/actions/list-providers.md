# Bridge: List Providers

Retrieves supported providers from Bridge.

```
POST https://connect.mindcloud.co/v2/universal/apps/bridge/actions/list-providers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridge/actions/list-providers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridge/actions/list-providers/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryCode` | string | no | Filter the countries you need. When multiple values are specified, they are combined using an `OR` operation |
| `capabilities` | string | no | Filter the provider capabilities you need. When multiple values are specified, they are combined using an `AND` operation |
| `aggregationReleaseStatus` | string | no | Filter the deployment states of the providers' aggregation capabilities. When multiple values are specified, they are combined using an `OR` operation |
| `paymentReleaseStatus` | string | no | Filter the deployment states of the providers' payment capabilities. When multiple values are specified, they are combined using an `OR` operation |
| `segment` | string | no | Filter the segment of the providers. When multiple values are specified, they are combined using an `OR` operation |
| `providerEnvironments` | string | no | Filter the environment of the providers. When multiple values are specified, they are combined using an `OR` operation |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bridge API returns.

## Native endpoint

Through the native Bridge API, this operation is `GET /providers` (base URL `https://api.bridgeapi.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-providers.md) for the provider-specific parameters and requirements.

