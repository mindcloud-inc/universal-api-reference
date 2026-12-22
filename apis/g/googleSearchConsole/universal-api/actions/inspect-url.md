# Google Search Console: Inspect URL



```
POST https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/inspect-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Search Console `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/inspect-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inspectionUrl": "https://www.example.com/page",
    "siteUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleSearchConsole/actions/inspect-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inspectionUrl": "https://www.example.com/page",
      "siteUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inspectionUrl` | string | yes | Fully-qualified URL to inspect. It must be under the property specified in Site URL. Example: `https://www.example.com/page`. |
| `siteUrl` | list<string> | yes | The Search Console property URL that contains the inspected URL. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `languageCode` | string | no | Optional IETF BCP-47 language code for translated issue messages. Google defaults this to en-US. Default: `en-US`. Example: `en-US`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Google Search Console API returns.

## Native endpoint

Through the native Google Search Console API, this operation is `POST https://searchconsole.googleapis.com/v1/urlInspection/index:inspect` (base URL `https://www.googleapis.com/webmasters/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/inspect-url.md) for the provider-specific parameters and requirements.

