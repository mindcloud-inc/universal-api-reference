# OpenFDA: List OpenFDA Download Metadata

Retrieves download metadata for OpenFDA datasets.

```
POST https://connect.mindcloud.co/v2/universal/apps/openFDA/actions/list-openfda-download-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenFDA `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openFDA/actions/list-openfda-download-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openFDA/actions/list-openfda-download-metadata/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {},
      "results": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta` | object | OpenFDA metadata including disclaimer, license, and last updated date. |
| `results` | object | Download metadata grouped by openFDA noun and endpoint, including total records, export dates, and partition download file URLs. |

## Native endpoint

Through the native OpenFDA API, this operation is `GET /download.json` (base URL `https://api.fda.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-openfda-download-metadata.md) for the provider-specific parameters and requirements.

