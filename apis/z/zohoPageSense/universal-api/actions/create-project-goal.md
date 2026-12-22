# Zoho PageSense: Create Project Goal

Creates a project goal in Zoho PageSense.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/create-project-goal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho PageSense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/create-project-goal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalName": "Ava Chen",
    "projectLinkname": "https://example.com",
    "projectgoal.displayName": "Ava Chen",
    "projectgoal.goalType": 1,
    "projectgoal.projectLinkname": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/create-project-goal/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalName": "Ava Chen",
      "projectLinkname": "https://example.com",
      "projectgoal.displayName": "Ava Chen",
      "projectgoal.goalType": 1,
      "projectgoal.projectLinkname": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `portalName` | string | yes | Portal identifier in the path. |
| `projectLinkname` | string | yes | Project linkname in the path. |
| `projectgoal.displayName` | string | yes | Human-readable goal name. |
| `projectgoal.goalType` | number | yes | Goal type code from Zoho PageSense. |
| `projectgoal.projectLinkname` | string | yes | Project linkname inside the request body. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "projectgoals": [
        {
          "displayName": "Ava Chen",
          "goalId": 1,
          "goalStatus": 1,
          "linkname": "https://example.com",
          "projectLinkname": "https://example.com",
          "success": true
        }
      ],
      "statusCode": "string",
      "statusString": "string",
      "timeTakenToProcessTheRequest": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `projectgoals[].displayName` | string |  |
| `projectgoals[].goalId` | number |  |
| `projectgoals[].goalStatus` | number |  |
| `projectgoals[].linkname` | string |  |
| `projectgoals[].projectLinkname` | string |  |
| `projectgoals[].success` | boolean |  |
| `statusCode` | string |  |
| `statusString` | string |  |
| `timeTakenToProcessTheRequest` | string |  |

## Native endpoint

Through the native Zoho PageSense API, this operation is `POST /portal/:portalName/projectgoals/:projectLinkname` (base URL `https://pagesense.zoho.com/pagesense/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project-goal.md) for the provider-specific parameters and requirements.

