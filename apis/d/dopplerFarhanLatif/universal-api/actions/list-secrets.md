# Doppler Farhan Latif: List Secrets

Retrieves secrets from a Doppler config.

```
POST https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/list-secrets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doppler Farhan Latif `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/list-secrets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string",
    "config": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/list-secrets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "string",
      "config": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | Unique identifier for the project object. |
| `config` | string | yes | Name of the config object. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `include_dynamic_secrets` | boolean | no | Whether to issue leases and include dynamic secret values. Default: `false`. |
| `dynamic_secrets_ttl_sec` | number | no | Seconds until dynamic leases expire. Must be used with Include Dynamic Secrets. |
| `secrets` | string | no | Comma-separated list of secrets to include in the response. |
| `include_managed_secrets` | boolean | no | Whether to include Doppler auto-generated managed secrets. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "secrets": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `secrets` | object | Returned secrets object. Values can contain sensitive data. |
| `success` | boolean |  |

## Native endpoint

Through the native Doppler Farhan Latif API, this operation is `GET /v3/configs/config/secrets` (base URL `https://api.doppler.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-secrets.md) for the provider-specific parameters and requirements.

