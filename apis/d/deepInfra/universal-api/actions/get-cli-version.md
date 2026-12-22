# Deep Infra: Get CLI Version



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-cli-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-cli-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "version": "0.0.0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-cli-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "version": "0.0.0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `version` | string | yes | Installed DeepInfra CLI version to check against the latest available version. Example: `0.0.0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "latest": "string",
      "min": "string",
      "update": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `latest` | string | Latest available CLI version. |
| `min` | string | Minimum supported CLI version. |
| `update` | string | CLI version that should be used for update checks. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /cli/version` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cli-version.md) for the provider-specific parameters and requirements.

