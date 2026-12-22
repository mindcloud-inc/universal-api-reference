# Firebase: Remove Analytics From Project

Removes Google Analytics from a Firebase project.

```
POST https://connect.mindcloud.co/v2/universal/apps/firebase/actions/remove-analytics-from-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firebase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebase/actions/remove-analytics-from-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firebase/actions/remove-analytics-from-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Firebase project ID. |
| `analyticsPropertyId` | string | no | Google Analytics property ID associated with the Firebase project. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Connector success marker for Firebase empty responses; a successful HTTP status indicates completion. |

## Native endpoint

Through the native Firebase API, this operation is `POST /v1beta1/projects/[:projectId]:removeAnalytics` (base URL `https://firebase.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-analytics-from-project.md) for the provider-specific parameters and requirements.

