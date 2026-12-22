# DataForB2B: Enrich Profile

Retrieves enriched profile data from DataForB2B.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/enrich-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForB2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/enrich-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileIdentifier": "https://www.linkedin.com/in/satyanadella/"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/enrich-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileIdentifier": "https://www.linkedin.com/in/satyanadella/"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileIdentifier` | string | yes | Profile URL or profile ID to enrich. Default: `https://www.linkedin.com/in/satyanadella/`. |
| `enrichProfile` | boolean | no | Whether to fetch the full profile object. Default: `true`. |
| `enrichWorkEmail` | boolean | no | Whether to enrich the work email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "personal_email": {},
      "phone": {},
      "profile": {},
      "work_email": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `personal_email` | object |  |
| `phone` | object |  |
| `profile` | object |  |
| `work_email` | object |  |

## Native endpoint

Through the native DataForB2B API, this operation is `POST /enrich/profile` (base URL `https://api.dataforb2b.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-profile.md) for the provider-specific parameters and requirements.

