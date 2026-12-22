# Xata: Update GitHub App installation



```
POST https://connect.mindcloud.co/v2/universal/apps/xata/actions/update-github-app-installation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xata/actions/update-github-app-installation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationID": "string",
    "githubInstallationID": "string",
    "installationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xata/actions/update-github-app-installation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationID": "string",
      "githubInstallationID": "string",
      "installationId": 1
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
| `githubInstallationID` | string | yes | Unique identifier of the GitHub installation record |
| `installationId` | number | yes | GitHub App installation ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "installationId": 1,
      "organization": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Timestamp when the installation was created |
| `id` | string | Unique identifier of the installation record |
| `installationId` | number | GitHub App installation ID |
| `organization` | string | Organization ID this installation belongs to |
| `updatedAt` | date | Timestamp when the installation was last updated |

## Native endpoint

Through the native Xata API, this operation is `PUT /organizations/:organizationID/githubapp/installations/:githubInstallationID` (base URL `https://api.xata.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-github-app-installation.md) for the provider-specific parameters and requirements.

