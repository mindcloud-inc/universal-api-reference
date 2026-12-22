# UpGuard: Retrieve Typosquat Details

Retrieves typosquat details for a domain in UpGuard.

```
POST https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/retrieve-typosquat-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpGuard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/retrieve-typosquat-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/retrieve-typosquat-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | The domain for which to return typosquat details |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ignored": [
        {
          "aRecords": [
            "string"
          ],
          "country": "string",
          "hostname": "Ava Chen",
          "mxRecords": [
            "string"
          ],
          "nsRecords": [
            "string"
          ],
          "permutationType": "string"
        }
      ],
      "registered": [
        {
          "aRecords": [
            "string"
          ],
          "country": "string",
          "dateDetected": "string",
          "hostname": "Ava Chen",
          "nsRecords": [
            "string"
          ],
          "permutationType": "string"
        }
      ],
      "unregistered": [
        {
          "hostname": "Ava Chen",
          "permutationType": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ignored[].aRecords[]` | string |  |
| `ignored[].country` | string |  |
| `ignored[].hostname` | string |  |
| `ignored[].mxRecords[]` | string |  |
| `ignored[].nsRecords[]` | string |  |
| `ignored[].permutationType` | string |  |
| `registered[].aRecords[]` | string |  |
| `registered[].country` | string |  |
| `registered[].dateDetected` | string |  |
| `registered[].hostname` | string |  |
| `registered[].nsRecords[]` | string |  |
| `registered[].permutationType` | string |  |
| `unregistered[].hostname` | string |  |
| `unregistered[].permutationType` | string |  |

## Native endpoint

Through the native UpGuard API, this operation is `GET /typosquat/details` (base URL `https://cyber-risk.upguard.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-typosquat-details.md) for the provider-specific parameters and requirements.

