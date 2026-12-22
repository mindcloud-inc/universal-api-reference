# CINCEL: Download Team Signed Documents ZIP



```
POST https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/download-team-signed-documents-zip/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CINCEL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/download-team-signed-documents-zip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "team": "string",
    "takeout": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/download-team-signed-documents-zip/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "team": "string",
      "takeout": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `team` | string | yes | Team UUID from the path. |
| `takeout` | string | yes | Year or year-month period, for example `2026` or `2026-04`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Team takeout ZIP payload, exposed as a raw string by the current runtime mapping once signed documents exist for the requested period. |

## Native endpoint

Through the native CINCEL API, this operation is `GET /teams/:team/:takeout.zip` (base URL `https://api.cincel.digital/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-team-signed-documents-zip.md) for the provider-specific parameters and requirements.

