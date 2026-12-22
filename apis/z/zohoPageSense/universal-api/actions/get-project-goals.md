# Zoho PageSense: Get Project Goals

Retrieves project goals from Zoho PageSense.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/get-project-goals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho PageSense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/get-project-goals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalName": "Ava Chen",
    "projectLinkname": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/get-project-goals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalName": "Ava Chen",
      "projectLinkname": "https://example.com"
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
          "elementCssSelector": "string",
          "goalStatus": 1,
          "goalType": 1,
          "goalUrl": "https://example.com",
          "linkname": "https://example.com"
        }
      ],
      "statusCode": "string",
      "statusString": "string"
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
| `projectgoals[].elementCssSelector` | string |  |
| `projectgoals[].goalStatus` | number |  |
| `projectgoals[].goalType` | number |  |
| `projectgoals[].goalUrl` | string |  |
| `projectgoals[].linkname` | string |  |
| `statusCode` | string |  |
| `statusString` | string |  |

## Native endpoint

Through the native Zoho PageSense API, this operation is `GET /portal/:portalName/projectgoals/:projectLinkname` (base URL `https://pagesense.zoho.com/pagesense/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-goals.md) for the provider-specific parameters and requirements.

