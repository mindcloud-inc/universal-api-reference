# InsightIQ: Get Creator Contact Info

Retrieves creator contact information from InsightIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-creator-contact-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InsightIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-creator-contact-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string",
    "workPlatformId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-creator-contact-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string",
      "workPlatformId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Identifier of the profile: username or profile URL |
| `workPlatformId` | string | yes | Work platform ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact_details": {},
      "profile": {},
      "work_platform": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact_details` | object |  |
| `profile` | object |  |
| `work_platform` | object |  |

## Native endpoint

Through the native InsightIQ API, this operation is `POST /v1/social/creators/profiles/contact-info` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-creator-contact-info.md) for the provider-specific parameters and requirements.

