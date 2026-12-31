# Acumatica: Create Lead



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/create-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/create-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/create-lead/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `firstName` | object | no |  |
| `firstName.value` | string | no |  |
| `lastName` | object | no |  |
| `lastName.value` | string | no |  |
| `email` | object | no |  |
| `email.value` | string | no | Example: `user@example.com`. |
| `companyName` | object | no |  |
| `companyName.value` | string | no |  |
| `leadClass` | object | no |  |
| `leadClass.value` | string | no | Enter a lead class ID configured in Acumatica. |
| `owner` | object | no |  |
| `owner.value` | string | no | Enter the Acumatica user ID. If you specify a workgroup, the owner must belong to it. |
| `address` | object | no |  |
| `address.addressLine1` | object | no |  |
| `address.addressLine1.value` | string | no |  |
| `address.addressLine2` | object | no |  |
| `address.addressLine2.value` | string | no |  |
| `address.city` | object | no |  |
| `address.city.value` | string | no |  |
| `address.state` | object | no |  |
| `address.state.value` | string | no | Use the state or province code for the selected country. |
| `address.postalCode` | object | no |  |
| `address.postalCode.value` | string | no |  |
| `address.country` | object | no |  |
| `address.country.value` | string | no | Use the two-letter country code. |
| `phone1` | object | no |  |
| `phone1.value` | string | no |  |
| `jobTitle` | object | no |  |
| `jobTitle.value` | string | no |  |
| `webSite` | object | no |  |
| `webSite.value` | string | no |  |
| `source` | object | no |  |
| `source.value` | list<string> | no | One of: `Campaign`, `Organic Search`, `Other`, `Phone Inquiry`, `Purchased List`, `Referral`, `Web`. |
| `description` | object | no |  |
| `description.value` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phone2` | object | no |  |
| `phone2.value` | string | no |  |
| `title` | object | no |  |
| `title.value` | string | no |  |
| `workgroup` | object | no |  |
| `workgroup.value` | string | no | Enter the workgroup name as shown in Acumatica. |
| `contactMethod` | object | no |  |
| `contactMethod.value` | list<string> | no | One of: `Any`, `Email`, `Fax`, `Mail`, `Phone`. |
| `doNotEmail` | object | no |  |
| `doNotEmail.value` | boolean | no |  |
| `doNotCall` | object | no |  |
| `doNotCall.value` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": {
        "value": true
      },
      "businessAccount": {},
      "companyName": {
        "value": "Ava Chen"
      },
      "contactMethod": {
        "value": "string"
      },
      "convertedBy": {},
      "custom": {},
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
      "fax": {},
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
      "languageOrLocale": {},
      "lastIncomingActivity": {},
      "lastModifiedDateTime": {
        "value": "2026-05-07T12:00:00.000Z"
      },
      "lastName": {
        "value": "Chen"
      },
      "lastOutgoingActivity": {},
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
      "noteID": {
        "value": "string"
      },
      "owner": {
        "value": "string"
      },
      "ownerEmployeeName": {
        "value": "Ava Chen"
      },
      "parentAccount": {},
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
      "phone3": {},
      "phone3Type": {
        "value": "string"
      },
      "qualificationDate": {},
      "reason": {
        "value": "string"
      },
      "refContactID": {},
      "rowNumber": 1,
      "source": {
        "value": "string"
      },
      "sourceCampaign": {},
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
| `active` | object |  |
| `active.value` | boolean |  |
| `businessAccount` | object |  |
| `companyName` | object |  |
| `companyName.value` | string |  |
| `contactMethod` | object |  |
| `contactMethod.value` | string |  |
| `convertedBy` | object |  |
| `custom` | object |  |
| `description` | object |  |
| `description.value` | string |  |
| `doNotCall` | object |  |
| `doNotCall.value` | boolean |  |
| `doNotEmail` | object |  |
| `doNotEmail.value` | boolean |  |
| `doNotFax` | object |  |
| `doNotFax.value` | boolean |  |
| `doNotMail` | object |  |
| `doNotMail.value` | boolean |  |
| `duplicate` | object |  |
| `duplicate.value` | string |  |
| `duplicateFound` | object |  |
| `duplicateFound.value` | boolean |  |
| `email` | object |  |
| `email.value` | string |  |
| `fax` | object |  |
| `faxType` | object |  |
| `faxType.value` | string |  |
| `firstName` | object |  |
| `firstName.value` | string |  |
| `id` | string |  |
| `jobTitle` | object |  |
| `jobTitle.value` | string |  |
| `languageOrLocale` | object |  |
| `lastIncomingActivity` | object |  |
| `lastModifiedDateTime` | object |  |
| `lastModifiedDateTime.value` | date |  |
| `lastName` | object |  |
| `lastName.value` | string |  |
| `lastOutgoingActivity` | object |  |
| `leadClass` | object |  |
| `leadClass.value` | string |  |
| `leadDisplayName` | object |  |
| `leadDisplayName.value` | string |  |
| `leadID` | object |  |
| `leadID.value` | number |  |
| `Links` | object |  |
| `Links.files:put` | string |  |
| `Links.self` | string |  |
| `noMarketing` | object |  |
| `noMarketing.value` | boolean |  |
| `noMassMail` | object |  |
| `noMassMail.value` | boolean |  |
| `noteID` | object |  |
| `noteID.value` | string |  |
| `owner` | object |  |
| `owner.value` | string |  |
| `ownerEmployeeName` | object |  |
| `ownerEmployeeName.value` | string |  |
| `parentAccount` | object |  |
| `phone1` | object |  |
| `phone1.value` | string |  |
| `phone1Type` | object |  |
| `phone1Type.value` | string |  |
| `phone2` | object |  |
| `phone2.value` | string |  |
| `phone2Type` | object |  |
| `phone2Type.value` | string |  |
| `phone3` | object |  |
| `phone3Type` | object |  |
| `phone3Type.value` | string |  |
| `qualificationDate` | object |  |
| `reason` | object |  |
| `reason.value` | string |  |
| `refContactID` | object |  |
| `rowNumber` | number |  |
| `source` | object |  |
| `source.value` | string |  |
| `sourceCampaign` | object |  |
| `status` | object |  |
| `status.value` | string |  |
| `title` | object |  |
| `title.value` | string |  |
| `webSite` | object |  |
| `webSite.value` | string |  |
| `workgroup` | object |  |
| `workgroup.value` | string |  |
| `workgroupDescription` | object |  |
| `workgroupDescription.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `PUT /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Lead` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-lead.md) for the provider-specific parameters and requirements.

