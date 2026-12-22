# Acumatica: List Leads



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-leads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated entity fields to return. Example: `LeadID,LeadDisplayName,CompanyName,Status,Owner`. |
| `expand` | string | no | Comma-separated detail or linked entities to expand. Example: `Address,Attributes`. |
| `filter` | string | no | Acumatica OData filter expression used to qualify returned records. Example: `Active eq true`. |
| `custom` | string | no | Comma-separated fields outside the contract in View.Field format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": {
        "value": true
      },
      "businessAccount": {
        "value": "string"
      },
      "companyName": {
        "value": "Ava Chen"
      },
      "contactMethod": {
        "value": "string"
      },
      "convertedBy": {
        "value": "string"
      },
      "description": {
        "value": "string"
      },
      "doNotCall": {
        "value": true
      },
      "doNotEmail": {
        "value": true
      },
      "doNotFax": {
        "value": true
      },
      "doNotMail": {
        "value": true
      },
      "duplicate": {
        "value": "string"
      },
      "duplicateFound": {
        "value": true
      },
      "email": {
        "value": "ava@example.com"
      },
      "fax": {
        "value": "string"
      },
      "faxType": {
        "value": "string"
      },
      "firstName": {
        "value": "Ava"
      },
      "id": "string",
      "jobTitle": {
        "value": "string"
      },
      "languageOrLocale": {
        "value": "string"
      },
      "lastIncomingActivity": {
        "value": "string"
      },
      "lastModifiedDateTime": {
        "value": "string"
      },
      "lastName": {
        "value": "Chen"
      },
      "lastOutgoingActivity": {
        "value": "string"
      },
      "leadClass": {
        "value": "string"
      },
      "leadDisplayName": {
        "value": "Ava Chen"
      },
      "leadID": {
        "value": 1
      },
      "Links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "noMarketing": {
        "value": true
      },
      "noMassMail": {
        "value": true
      },
      "note": {
        "value": "string"
      },
      "noteID": {
        "value": "string"
      },
      "owner": {
        "value": "string"
      },
      "ownerEmployeeName": {
        "value": "Ava Chen"
      },
      "parentAccount": {
        "value": "string"
      },
      "phone1": {
        "value": "string"
      },
      "phone1Type": {
        "value": "string"
      },
      "phone2": {
        "value": "string"
      },
      "phone2Type": {
        "value": "string"
      },
      "phone3": {
        "value": "string"
      },
      "phone3Type": {
        "value": "string"
      },
      "qualificationDate": {
        "value": "string"
      },
      "reason": {
        "value": "string"
      },
      "refContactID": {
        "value": 1
      },
      "rowNumber": 1,
      "source": {
        "value": "string"
      },
      "sourceCampaign": {
        "value": "string"
      },
      "status": {
        "value": "string"
      },
      "title": {
        "value": "string"
      },
      "webSite": {
        "value": "string"
      },
      "workgroup": {
        "value": "string"
      },
      "workgroupDescription": {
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
| `active.value` | boolean |  |
| `businessAccount.value` | string |  |
| `companyName.value` | string |  |
| `contactMethod.value` | string |  |
| `convertedBy.value` | string |  |
| `description.value` | string |  |
| `doNotCall.value` | boolean |  |
| `doNotEmail.value` | boolean |  |
| `doNotFax.value` | boolean |  |
| `doNotMail.value` | boolean |  |
| `duplicate.value` | string |  |
| `duplicateFound.value` | boolean |  |
| `email.value` | string |  |
| `fax.value` | string |  |
| `faxType.value` | string |  |
| `firstName.value` | string |  |
| `id` | string |  |
| `jobTitle.value` | string |  |
| `languageOrLocale.value` | string |  |
| `lastIncomingActivity.value` | string |  |
| `lastModifiedDateTime.value` | string |  |
| `lastName.value` | string |  |
| `lastOutgoingActivity.value` | string |  |
| `leadClass.value` | string |  |
| `leadDisplayName.value` | string |  |
| `leadID.value` | number |  |
| `Links.files:put` | string |  |
| `Links.self` | string |  |
| `noMarketing.value` | boolean |  |
| `noMassMail.value` | boolean |  |
| `note.value` | string |  |
| `noteID.value` | string |  |
| `owner.value` | string |  |
| `ownerEmployeeName.value` | string |  |
| `parentAccount.value` | string |  |
| `phone1.value` | string |  |
| `phone1Type.value` | string |  |
| `phone2.value` | string |  |
| `phone2Type.value` | string |  |
| `phone3.value` | string |  |
| `phone3Type.value` | string |  |
| `qualificationDate.value` | string |  |
| `reason.value` | string |  |
| `refContactID.value` | number |  |
| `rowNumber` | number |  |
| `source.value` | string |  |
| `sourceCampaign.value` | string |  |
| `status.value` | string |  |
| `title.value` | string |  |
| `webSite.value` | string |  |
| `workgroup.value` | string |  |
| `workgroupDescription.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Lead` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-leads.md) for the provider-specific parameters and requirements.

