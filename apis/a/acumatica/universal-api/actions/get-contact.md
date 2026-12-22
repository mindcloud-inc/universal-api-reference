# Acumatica: Get Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "88123b2c-d87f-e411-beca-00b56d0561c2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "88123b2c-d87f-e411-beca-00b56d0561c2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Acumatica entity ID (GUID) returned in the record's id field. Example: `88123b2c-d87f-e411-beca-00b56d0561c2`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated entity fields to return. Example: `ContactID,DisplayName,Email,Status`. |
| `expand` | string | no | Comma-separated detail or linked entities to expand. Example: `Address,Attributes`. |
| `custom` | string | no | Comma-separated custom fields to return. Example: `DisplayName,Email`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "Active": {
        "value": true
      },
      "CompanyName": {
        "value": "Ava Chen"
      },
      "ContactClass": {
        "value": "string"
      },
      "ContactID": {
        "value": 1
      },
      "ContactMethod": {
        "value": "string"
      },
      "DisplayName": {
        "value": "Ava Chen"
      },
      "DoNotCall": {
        "value": true
      },
      "DoNotEmail": {
        "value": true
      },
      "DoNotFax": {
        "value": true
      },
      "DoNotMail": {
        "value": true
      },
      "Duplicate": {
        "value": "string"
      },
      "DuplicateFound": {
        "value": true
      },
      "Email": {
        "value": "ava@example.com"
      },
      "FaxType": {
        "value": "string"
      },
      "FirstName": {
        "value": "Ava"
      },
      "id": "string",
      "JobTitle": {
        "value": "string"
      },
      "LastModifiedDateTime": {
        "value": "string"
      },
      "LastName": {
        "value": "Chen"
      },
      "NoMarketing": {
        "value": true
      },
      "NoMassMail": {
        "value": true
      },
      "note": {
        "value": "string"
      },
      "NoteID": {
        "value": "string"
      },
      "OverrideAccountAddress": {
        "value": true
      },
      "Owner": {
        "value": "string"
      },
      "OwnerEmployeeName": {
        "value": "Ava Chen"
      },
      "Phone1": {
        "value": "string"
      },
      "Phone1Type": {
        "value": "string"
      },
      "Phone2Type": {
        "value": "string"
      },
      "Phone3Type": {
        "value": "string"
      },
      "rowNumber": 1,
      "Source": {
        "value": "string"
      },
      "Status": {
        "value": "string"
      },
      "Type": {
        "value": "string"
      },
      "Workgroup": {
        "value": "string"
      },
      "WorkgroupDescription": {
        "value": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links.files:put` | string |  |
| `_links.self` | string |  |
| `Active.value` | boolean |  |
| `CompanyName.value` | string |  |
| `ContactClass.value` | string |  |
| `ContactID.value` | number |  |
| `ContactMethod.value` | string |  |
| `DisplayName.value` | string |  |
| `DoNotCall.value` | boolean |  |
| `DoNotEmail.value` | boolean |  |
| `DoNotFax.value` | boolean |  |
| `DoNotMail.value` | boolean |  |
| `Duplicate.value` | string |  |
| `DuplicateFound.value` | boolean |  |
| `Email.value` | string |  |
| `FaxType.value` | string |  |
| `FirstName.value` | string |  |
| `id` | string |  |
| `JobTitle.value` | string |  |
| `LastModifiedDateTime.value` | string |  |
| `LastName.value` | string |  |
| `NoMarketing.value` | boolean |  |
| `NoMassMail.value` | boolean |  |
| `note.value` | string |  |
| `NoteID.value` | string |  |
| `OverrideAccountAddress.value` | boolean |  |
| `Owner.value` | string |  |
| `OwnerEmployeeName.value` | string |  |
| `Phone1.value` | string |  |
| `Phone1Type.value` | string |  |
| `Phone2Type.value` | string |  |
| `Phone3Type.value` | string |  |
| `rowNumber` | number |  |
| `Source.value` | string |  |
| `Status.value` | string |  |
| `Type.value` | string |  |
| `Workgroup.value` | string |  |
| `WorkgroupDescription.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Contact/:id` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

