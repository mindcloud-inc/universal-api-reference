# Xata: Get project resource limits



```
POST https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-default-project-limits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-default-project-limits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-default-project-limits/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationID` | string | yes | Unique identifier of the organization to get project limits for |

## Response

```json
{
  "success": true,
  "data": [
    {
      "maxBranches": 1,
      "maxDescriptionLength": 1,
      "maxInstances": 1,
      "minInstances": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `maxBranches` | number | Maximum number of branches allowed per project |
| `maxDescriptionLength` | number | Maximum character length allowed for project descriptions |
| `maxInstances` | number | Maximum number of database instances allowed per branch |
| `minInstances` | number | Minimum number of database instances required per branch |

## Native endpoint

Through the native Xata API, this operation is `GET /organizations/:organizationID/projects/limits` (base URL `https://api.xata.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-default-project-limits.md) for the provider-specific parameters and requirements.

