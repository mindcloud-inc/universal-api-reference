# Prospeo: Enrich Person with Verified Email Only

Retrieves enriched person data from Prospeo with verified email only.

```
POST https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/enrich-person-with-verified-email-only/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prospeo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/enrich-person-with-verified-email-only/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": {
      "full_name": "Satya Nadella",
      "company_website": "microsoft.com"
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/enrich-person-with-verified-email-only/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data": {"full_name":"Satya Nadella","company_website":"microsoft.com"}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | object | yes | Person datapoints used for matching. Default: `{"full_name":"Satya Nadella","company_website":"microsoft.com"}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {},
      "freeEnrichment": true,
      "person": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object |  |
| `freeEnrichment` | boolean |  |
| `person` | object |  |

## Native endpoint

Through the native Prospeo API, this operation is `POST /enrich-person` (base URL `https://api.prospeo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-person-with-verified-email-only.md) for the provider-specific parameters and requirements.

