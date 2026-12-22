# Remote Retrieval: Get Company Details

Retrieves company details from Remote Retrieval.

```
POST https://connect.mindcloud.co/v2/universal/apps/remoteRetrieval/actions/get-company-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Remote Retrieval `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remoteRetrieval/actions/get-company-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/remoteRetrieval/actions/get-company-details/run', {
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
      "address_1": "string",
      "address_2": "string",
      "city": "string",
      "company_email": "ava@example.com",
      "company_name": "Ava Chen",
      "created_date": "string",
      "state": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address_1` | string | Primary address line. |
| `address_2` | string | Secondary address line. |
| `city` | string | Company city. |
| `company_email` | string | Company email on the Remote Retrieval account. |
| `company_name` | string | Company name on the Remote Retrieval account. |
| `created_date` | string | Account creation date returned by Remote Retrieval. |
| `state` | string | Company state or province. |
| `zip` | string | Company postal code. |

## Native endpoint

Through the native Remote Retrieval API, this operation is `GET /api/v1/company-details` (base URL `https://www.remoteretrieval.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-details.md) for the provider-specific parameters and requirements.

