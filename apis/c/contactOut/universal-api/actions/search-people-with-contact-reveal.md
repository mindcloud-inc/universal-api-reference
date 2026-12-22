# ContactOut: Search People With Contact Reveal

Finds people in ContactOut with revealed contact information.

```
POST https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/search-people-with-contact-reveal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ContactOut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/search-people-with-contact-reveal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/search-people-with-contact-reveal/run', {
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
| `company` | string | no | Filter by current or past company. |
| `job_title` | string | no | Filter by job title. |
| `name` | string | no | Match people by name. |
| `page` | string | no | Results page number. |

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
| `profiles` | object | Map of LinkedIn profile URLs to people search results with revealed contact data. |
| `status_code` | number | HTTP-style status code returned by ContactOut. |

## Native endpoint

Through the native ContactOut API, this operation is `POST /v1/people/search` (base URL `https://api.contactout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-people-with-contact-reveal.md) for the provider-specific parameters and requirements.

