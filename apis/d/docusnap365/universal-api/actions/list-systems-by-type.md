# Docusnap365: List Systems By Type



```
POST https://connect.mindcloud.co/v2/universal/apps/docusnap365/actions/list-systems-by-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docusnap365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docusnap365/actions/list-systems-by-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "typeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docusnap365/actions/list-systems-by-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "typeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `typeId` | string | yes | The Docusnap365 system type ID to filter by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "buildingId": "string",
      "degId": "string",
      "domainId": "string",
      "firstInventoryTimeUtc": "2026-05-07T12:00:00.000Z",
      "fqdn": "string",
      "iconId": "string",
      "id": "string",
      "isVirtual": true,
      "jobStartedAtUtc": "2026-05-07T12:00:00.000Z",
      "label": "string",
      "lastInventoryTimeUtc": "2026-05-07T12:00:00.000Z",
      "lastLoggedOnUser": "string",
      "module": "string",
      "name": "Ava Chen",
      "organizationId": "string",
      "os": "string",
      "platformId": "string",
      "realm": "string",
      "resourceTypeId": "string",
      "scope": "string",
      "segment": "string",
      "siteId": "string",
      "status": "string",
      "userDefined": true,
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `buildingId` | string |  |
| `degId` | string |  |
| `domainId` | string |  |
| `firstInventoryTimeUtc` | date |  |
| `fqdn` | string |  |
| `iconId` | string |  |
| `id` | string |  |
| `isVirtual` | boolean |  |
| `jobStartedAtUtc` | date |  |
| `label` | string |  |
| `lastInventoryTimeUtc` | date |  |
| `lastLoggedOnUser` | string |  |
| `module` | string |  |
| `name` | string |  |
| `organizationId` | string |  |
| `os` | string |  |
| `platformId` | string |  |
| `realm` | string |  |
| `resourceTypeId` | string |  |
| `scope` | string |  |
| `segment` | string |  |
| `siteId` | string |  |
| `status` | string |  |
| `userDefined` | boolean |  |
| `userId` | string |  |

## Native endpoint

Through the native Docusnap365 API, this operation is `GET /api/v2/segment/systems/type/:typeId` (base URL `https://api.docusnap365.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-systems-by-type.md) for the provider-specific parameters and requirements.

