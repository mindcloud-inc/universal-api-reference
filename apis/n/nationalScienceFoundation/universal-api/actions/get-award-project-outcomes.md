# National Science Foundation: Get Award Project Outcomes

Retrieves a project outcomes report from National Science Foundation.

```
POST https://connect.mindcloud.co/v2/universal/apps/nationalScienceFoundation/actions/get-award-project-outcomes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a National Science Foundation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalScienceFoundation/actions/get-award-project-outcomes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1052893"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nationalScienceFoundation/actions/get-award-project-outcomes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1052893"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Award unique identifier whose project outcomes report should be retrieved, such as 1052893. Example: `1052893`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeAwd": "string",
      "agency": "string",
      "awardeeName": "Ava Chen",
      "estimatedTotalAmt": "string",
      "expDate": "string",
      "histAwd": "string",
      "id": "string",
      "pdPIName": "Ava Chen",
      "projectOutComesReport": "string",
      "startDate": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeAwd` | string |  |
| `agency` | string |  |
| `awardeeName` | string |  |
| `estimatedTotalAmt` | string |  |
| `expDate` | string |  |
| `histAwd` | string |  |
| `id` | string |  |
| `pdPIName` | string |  |
| `projectOutComesReport` | string |  |
| `startDate` | string |  |
| `title` | string |  |

## Native endpoint

Through the native National Science Foundation API, this operation is `GET /awards/[:id]/projectoutcomes.json` (base URL `https://api.nsf.gov/services/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-award-project-outcomes.md) for the provider-specific parameters and requirements.

