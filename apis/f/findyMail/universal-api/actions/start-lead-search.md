# FindyMail: Start Lead Search

Starts a lead search in FindyMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/start-lead-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FindyMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/start-lead-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "SaaS companies in US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/start-lead-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "SaaS companies in US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Natural-language lead search query. Example: `SaaS companies in US`. |
| `limit` | number | no | Maximum number of lead results to request. Example: `100`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `config.findContact` | boolean | no | Whether FindyMail should find a contact for each matching company. Default: `true`. |
| `config.findEmail` | boolean | no | Whether FindyMail should find an email for each matching contact. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "contact_email": "ava@example.com",
          "domain": "string",
          "name": "Ava Chen"
        }
      ],
      "hash": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Lead search results returned when the API responds synchronously. |
| `data[].contact_email` | string | Email returned for the matching contact. |
| `data[].domain` | string | Matched company domain. |
| `data[].name` | string | Matched company name. |
| `hash` | string | Async search job hash returned by the Lead Finder API at runtime. |

## Native endpoint

Through the native FindyMail API, this operation is `POST /api/intellimatch/search` (base URL `https://app.findymail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-lead-search.md) for the provider-specific parameters and requirements.

