# ContactOut: Get Decision Makers By LinkedIn Company URL

Retrieves decision makers by LinkedIn company URL from ContactOut.

```
POST https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/get-decision-makers-by-linked-in-company-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ContactOut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/get-decision-makers-by-linked-in-company-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkedin_url": "https://linkedin.com/company/contactout"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/get-decision-makers-by-linked-in-company-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkedin_url": "https://linkedin.com/company/contactout"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkedin_url` | string | yes | LinkedIn company URL to inspect for decision makers. Example: `https://linkedin.com/company/contactout`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "metadata": {},
      "profiles": {},
      "status_code": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | API response message. |
| `metadata` | object | Paging and result metadata. |
| `profiles` | object | Map of LinkedIn profile URLs to decision-maker profile summaries. |
| `status_code` | number | HTTP-style status code returned by ContactOut. |

## Native endpoint

Through the native ContactOut API, this operation is `GET /v1/people/decision-makers` (base URL `https://api.contactout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-decision-makers-by-linked-in-company-url.md) for the provider-specific parameters and requirements.

