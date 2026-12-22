# e-Gov: List Licenses

Retrieves dataset licenses from e-Gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGov/actions/list-licenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a e-Gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGov/actions/list-licenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGov/actions/list-licenses/run', {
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
      "domain_content": "string",
      "domain_data": "string",
      "domain_software": "string",
      "family": "string",
      "id": "string",
      "is_generic": "string",
      "is_okd_compliant": true,
      "is_osi_compliant": true,
      "maintainer": "string",
      "od_conformance": "string",
      "osd_conformance": "string",
      "status": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain_content` | string |  |
| `domain_data` | string |  |
| `domain_software` | string |  |
| `family` | string |  |
| `id` | string |  |
| `is_generic` | string |  |
| `is_okd_compliant` | boolean |  |
| `is_osi_compliant` | boolean |  |
| `maintainer` | string |  |
| `od_conformance` | string |  |
| `osd_conformance` | string |  |
| `status` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native e-Gov API, this operation is `GET /license_list` (base URL `https://data.e-gov.go.jp/data/api/action`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-licenses.md) for the provider-specific parameters and requirements.

