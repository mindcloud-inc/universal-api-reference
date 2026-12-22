# Google Contacts: Batch Get Contact Groups

Retrieves multiple contact groups from Google Contacts.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/batch-get-contact-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Contacts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/batch-get-contact-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceNames": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/batch-get-contact-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceNames": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resourceNames` | string | yes | One contact group resource name. Use a single value for stable query serialization. |
| `groupFields` | string | no | Comma-separated ContactGroup fields to include. Default: `name,groupType,memberCount,metadata`. |
| `maxMembers` | number | no | Maximum members returned per contact group. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "responses": [
        {
          "contactGroup": {
            "etag": "string",
            "formattedName": "Ava Chen",
            "groupType": "string",
            "memberCount": 1,
            "memberResourceNames": [
              "Ava Chen"
            ],
            "metadata": {
              "updateTime": "2026-05-07T12:00:00.000Z"
            },
            "name": "Ava Chen",
            "resourceName": "Ava Chen"
          },
          "requestedResourceName": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `responses[].contactGroup.etag` | string |  |
| `responses[].contactGroup.formattedName` | string |  |
| `responses[].contactGroup.groupType` | string |  |
| `responses[].contactGroup.memberCount` | number |  |
| `responses[].contactGroup.memberResourceNames[]` | string |  |
| `responses[].contactGroup.metadata.updateTime` | date |  |
| `responses[].contactGroup.name` | string |  |
| `responses[].contactGroup.resourceName` | string |  |
| `responses[].requestedResourceName` | string |  |

## Native endpoint

Through the native Google Contacts API, this operation is `GET /v1/contactGroups\:batchGet` (base URL `https://people.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-get-contact-groups.md) for the provider-specific parameters and requirements.

