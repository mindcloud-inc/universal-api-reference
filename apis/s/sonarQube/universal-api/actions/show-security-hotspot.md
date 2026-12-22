# SonarQube: Show Security Hotspot

Retrieves a security hotspot from SonarQube.

```
POST https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/show-security-hotspot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SonarQube `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/show-security-hotspot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hotspot": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/show-security-hotspot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hotspot": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hotspot` | string | yes | Security hotspot key. Required by /api/hotspots/show. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "key": "string",
      "message": "string",
      "project": {},
      "rule": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `key` | string |  |
| `message` | string |  |
| `project` | object |  |
| `rule` | object |  |

## Native endpoint

Through the native SonarQube API, this operation is `GET /api/hotspots/show` (base URL `https://sonarcloud.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-security-hotspot.md) for the provider-specific parameters and requirements.

