# Veracity Learning: List Activity Profile IDs

Lists activity profile IDs from Veracity Learning.

```
POST https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-activity-profile-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veracity Learning `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-activity-profile-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-activity-profile-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityId` | string | yes | Target activity IRI. |
| `since` | date | no | Return activity profile IDs updated after this timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "profileId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `profileId` | string | Activity profile document identifier available for the requested activity. |

## Native endpoint

Through the native Veracity Learning API, this operation is `GET /activities/profile` (base URL `https://sample-lrs-rafehwe.lrs.io/xapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-activity-profile-ids.md) for the provider-specific parameters and requirements.

