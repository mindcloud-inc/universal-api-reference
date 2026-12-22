# SimpleLocalize: Get Environment Status

Retrieves environment status from SimpleLocalize.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/get-environment-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SimpleLocalize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/get-environment-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "environmentKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/get-environment-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "environmentKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `environmentKey` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "labels": [
        "string"
      ],
      "numberOfKeys": 1,
      "numberOfLanguages": 1,
      "numberOfNonEmptyTranslations": 1,
      "resources": [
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
| `createdAt` | date |  |
| `labels` | array<string> |  |
| `numberOfKeys` | number |  |
| `numberOfLanguages` | number |  |
| `numberOfNonEmptyTranslations` | number |  |
| `resources` | array<object> |  |

## Native endpoint

Through the native SimpleLocalize API, this operation is `GET /api/v2/environments/{environmentKey}` (base URL `https://api.simplelocalize.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-environment-status.md) for the provider-specific parameters and requirements.

