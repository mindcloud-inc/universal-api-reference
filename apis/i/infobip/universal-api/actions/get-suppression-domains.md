# Infobip: Get Suppression Domains



```
POST https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-suppression-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infobip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-suppression-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-suppression-domains/run', {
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
| `page` | number | no | Requested page number. |
| `size` | number | no | Requested page size. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "paging": {
        "page": 1,
        "size": 1
      },
      "results": {
        "createBounces": true,
        "createComplaints": true,
        "dataAccess": "string",
        "deleteBounces": true,
        "deleteComplaints": true,
        "deleteOverquotas": true,
        "domainName": "Ava Chen",
        "readBounces": true,
        "readComplaints": true,
        "readOverquotas": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `paging` | object |  |
| `paging.page` | number |  |
| `paging.size` | number |  |
| `results` | array<object> |  |
| `results.createBounces` | boolean |  |
| `results.createComplaints` | boolean |  |
| `results.dataAccess` | string |  |
| `results.deleteBounces` | boolean |  |
| `results.deleteComplaints` | boolean |  |
| `results.deleteOverquotas` | boolean |  |
| `results.domainName` | string |  |
| `results.readBounces` | boolean |  |
| `results.readComplaints` | boolean |  |
| `results.readOverquotas` | boolean |  |

## Native endpoint

Through the native Infobip API, this operation is `GET /email/1/suppressions/domains` (base URL `https://rkpzwe.api.infobip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-suppression-domains.md) for the provider-specific parameters and requirements.

