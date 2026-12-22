# Doppler Farhan Latif: List Secret Names

Retrieves secret names from a Doppler config.

```
POST https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/list-secret-names/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doppler Farhan Latif `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/list-secret-names/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dopplerFarhanLatif/actions/list-secret-names/run', {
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
| `include_managed_secrets` | boolean | no | Whether to include Doppler auto-generated managed secrets. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "names": [
        "Ava Chen"
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `names` | array<string> |  |
| `success` | boolean |  |

## Native endpoint

Through the native Doppler Farhan Latif API, this operation is `GET /v3/configs/config/secrets/names` (base URL `https://api.doppler.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-secret-names.md) for the provider-specific parameters and requirements.

