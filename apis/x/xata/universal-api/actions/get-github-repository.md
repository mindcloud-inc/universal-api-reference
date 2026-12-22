# Xata: Get GitHub repository for branch



```
POST https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-github-repository/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-github-repository/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationID": "string",
    "projectID": "string",
    "branchID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-github-repository/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationID": "string",
      "projectID": "string",
      "branchID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationID` | string | yes | Unique identifier of the organization |
| `projectID` | string | yes | Unique identifier of the project |
| `branchID` | string | yes | Unique identifier of the branch |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mapping": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mapping` | object | Repository mapping details, null if no mapping exists |

## Native endpoint

Through the native Xata API, this operation is `GET /organizations/:organizationID/projects/:projectID/branches/:branchID/githubapp/repository` (base URL `https://api.xata.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-github-repository.md) for the provider-specific parameters and requirements.

