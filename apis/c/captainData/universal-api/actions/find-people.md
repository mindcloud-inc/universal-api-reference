# Captain Data: Find People

Finds a person in Captain Data by full name.

```
POST https://connect.mindcloud.co/v2/universal/apps/captainData/actions/find-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Captain Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captainData/actions/find-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fullName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/captainData/actions/find-people/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fullName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fullName` | string | yes | Exact full name to look up. |
| `companyName` | string | no | Optional company name to disambiguate the person search. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "li_profile_id": 1,
      "li_profile_url": "https://example.com",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `li_profile_id` | number |  |
| `li_profile_url` | string |  |
| `uid` | string |  |

## Native endpoint

Through the native Captain Data API, this operation is `GET /people/find` (base URL `https://api.captaindata.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-people.md) for the provider-specific parameters and requirements.

