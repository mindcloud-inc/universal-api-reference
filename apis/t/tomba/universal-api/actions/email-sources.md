# Tomba: Email Sources

Retrieves email sources from Tomba.

```
POST https://connect.mindcloud.co/v2/universal/apps/tomba/actions/email-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tomba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tomba/actions/email-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tomba/actions/email-sources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to retrieve source evidence for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "extracted_on": "2026-05-07T12:00:00.000Z",
          "last_seen_on": "2026-05-07T12:00:00.000Z",
          "still_on_page": true,
          "uri": "string",
          "website_url": "https://example.com"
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
| `[].extracted_on` | date |  |
| `[].last_seen_on` | date |  |
| `[].still_on_page` | boolean |  |
| `[].uri` | string |  |
| `[].website_url` | string |  |

## Native endpoint

Through the native Tomba API, this operation is `GET /email-sources` (base URL `https://api.tomba.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/email-sources.md) for the provider-specific parameters and requirements.

