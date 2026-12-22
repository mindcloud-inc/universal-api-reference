# FindyMail: Enrich Company

Retrieves company enrichment data from FindyMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/enrich-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FindyMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/enrich-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "stripe.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/enrich-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "stripe.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Company domain to enrich, for example stripe.com. Example: `stripe.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "company_size": "string",
      "country": "string",
      "description": "string",
      "domain": "string",
      "industry": "string",
      "linkedin_url": "https://example.com",
      "name": "Ava Chen",
      "region": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string | Company city. |
| `company_size` | string | Company size range. |
| `country` | string | Company country. |
| `description` | string | Company description. |
| `domain` | string | Company domain. |
| `industry` | string | Company industry. |
| `linkedin_url` | string | Company LinkedIn URL. |
| `name` | string | Company name. |
| `region` | string | Company region. |

## Native endpoint

Through the native FindyMail API, this operation is `POST /api/search/company` (base URL `https://app.findymail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-company.md) for the provider-specific parameters and requirements.

