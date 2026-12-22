# Zenvoices: Get Project By Code

Retrieves a project from Zenvoices by code.

```
POST https://connect.mindcloud.co/v2/universal/apps/zenvoices/actions/get-project-by-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zenvoices `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenvoices/actions/get-project-by-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenvoices/actions/get-project-by-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "administrationId": 1,
      "code": "string",
      "externalId": "string",
      "externalLastModificationTime": "2026-05-07T12:00:00.000Z",
      "isActive": true,
      "name": "Ava Chen",
      "projectLeaderFullName": "Ava Chen",
      "purchaseTaxCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `administrationId` | number | administrationId returned by Zenvoices. |
| `code` | string | code returned by Zenvoices. |
| `externalId` | string | externalId returned by Zenvoices. |
| `externalLastModificationTime` | date | externalLastModificationTime returned by Zenvoices. |
| `isActive` | boolean | isActive returned by Zenvoices. |
| `name` | string | name returned by Zenvoices. |
| `projectLeaderFullName` | string | projectLeaderFullName returned by Zenvoices. |
| `purchaseTaxCode` | string | purchaseTaxCode returned by Zenvoices. |

## Native endpoint

Through the native Zenvoices API, this operation is `GET /public-api/v1/projects` (base URL `https://app.zenvoices.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-by-code.md) for the provider-specific parameters and requirements.

