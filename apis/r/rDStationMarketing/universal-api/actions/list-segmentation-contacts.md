# RD Station Marketing: List Segmentation Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-segmentation-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RD Station Marketing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-segmentation-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-segmentation-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Segmentation ID in path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contacts": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "email": "ava@example.com",
          "lastConversionDate": "2026-05-07T12:00:00.000Z",
          "links": [
            {
              "href": "https://example.com"
            }
          ],
          "name": "Ava Chen",
          "uuid": "string"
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
| `contacts[].createdAt` | date |  |
| `contacts[].email` | string |  |
| `contacts[].lastConversionDate` | date |  |
| `contacts[].links[].href` | string |  |
| `contacts[].name` | string |  |
| `contacts[].uuid` | string |  |

## Native endpoint

Through the native RD Station Marketing API, this operation is `GET /platform/segmentations/:id/contacts` (base URL `https://api.rd.services`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-segmentation-contacts.md) for the provider-specific parameters and requirements.

