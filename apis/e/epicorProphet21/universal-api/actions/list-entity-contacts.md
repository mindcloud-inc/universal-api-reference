# Epicor Prophet 21: List Entity Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-entity-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Epicor Prophet 21 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-entity-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-entity-contacts/run', {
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
      "addressId": 1,
      "beeper": "string",
      "cellular": "string",
      "cellularExt": "string",
      "class1id": "string",
      "class2id": "string",
      "class3id": "string",
      "class4id": "string",
      "class5id": "string",
      "comments": "string",
      "deleteFlag": "string",
      "directFax": "string",
      "directPhone": "string",
      "emailAddress": "ava@example.com",
      "faxExt": "string",
      "firstName": "Ava",
      "homeAddress1": "string",
      "homeAddress2": "string",
      "homeEmailAddress": "ava@example.com",
      "homeFax": "string",
      "homePhone": "string",
      "id": "string",
      "lastName": "Chen",
      "loginId": "string",
      "mailstop": "string",
      "mi": "string",
      "noOfCycleDays": 1,
      "objectName": "Ava Chen",
      "phoneExt": "string",
      "salutation": "string",
      "title": "string",
      "url": "https://example.com",
      "userDefinedFields": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addressId` | number |  |
| `beeper` | string |  |
| `cellular` | string |  |
| `cellularExt` | string |  |
| `class1id` | string |  |
| `class2id` | string |  |
| `class3id` | string |  |
| `class4id` | string |  |
| `class5id` | string |  |
| `comments` | string |  |
| `deleteFlag` | string |  |
| `directFax` | string |  |
| `directPhone` | string |  |
| `emailAddress` | string |  |
| `faxExt` | string |  |
| `firstName` | string |  |
| `homeAddress1` | string |  |
| `homeAddress2` | string |  |
| `homeEmailAddress` | string |  |
| `homeFax` | string |  |
| `homePhone` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `loginId` | string |  |
| `mailstop` | string |  |
| `mi` | string |  |
| `noOfCycleDays` | number |  |
| `objectName` | string |  |
| `phoneExt` | string |  |
| `salutation` | string |  |
| `title` | string |  |
| `url` | string |  |
| `userDefinedFields` | object |  |

## Native endpoint

Through the native Epicor Prophet 21 API, this operation is `GET /api/entity/contacts` (base URL `{{credentials.apiUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entity-contacts.md) for the provider-specific parameters and requirements.

