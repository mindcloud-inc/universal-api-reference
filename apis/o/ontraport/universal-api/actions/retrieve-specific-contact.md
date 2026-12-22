# Ontraport: Retrieve Specific Contact

Retrieves a specific contact from Ontraport.

```
POST https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-specific-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ontraport `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-specific-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-specific-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "address2": "string",
      "affAmount": "string",
      "affPaypal": "string",
      "affSales": "string",
      "bindex": "string",
      "birthday": "2026-05-07T12:00:00.000Z",
      "bulkMail": "string",
      "bulkSms": "string",
      "ccExpirationDate": "2026-05-07T12:00:00.000Z",
      "ccExpirationMonth": "string",
      "ccExpirationYear": "string",
      "ccNumber": "string",
      "ccType": "string",
      "city": "string",
      "commish": "string",
      "company": "string",
      "contactCat": "string",
      "country": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "dla": "2026-05-07T12:00:00.000Z",
      "dlm": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "emailHash": "ava@example.com",
      "f2110": "2026-05-07T12:00:00.000Z",
      "facebookLink": "https://example.com",
      "fax": "string",
      "fbc": "string",
      "fbGender": "string",
      "fbp": "string",
      "firstname": "Ava",
      "freferrer": "string",
      "gcid": "string",
      "gclid": "string",
      "grade": "string",
      "gsid": "string",
      "gsn": "string",
      "hasMembership": "string",
      "homePhone": "string",
      "id": "string",
      "importId": "string",
      "instagramLink": "https://example.com",
      "ipAddy": "string",
      "ipAddyDisplay": "string",
      "lastCurrencyUsed": "string",
      "lastInboundSms": "string",
      "lastname": "Chen",
      "lCampaign": "string",
      "lContent": "string",
      "lead": "string",
      "liFatId": "string",
      "linkedinLink": "https://example.com",
      "lLeadSource": "string",
      "lMedium": "string",
      "lreferrer": "string",
      "lTerm": "string",
      "mrcAmount": "string",
      "mrcResult": "string",
      "mrcUnpaid": "string",
      "mriInvoiceNum": "string",
      "mriInvoiceTotal": "string",
      "nCampaign": "string",
      "nContent": "string",
      "nLeadSource": "string",
      "nMedia": "string",
      "nMedium": "string",
      "nTerm": "string",
      "numPurchased": "string",
      "officePhone": "string",
      "owed": "string",
      "owner": "string",
      "priority": "string",
      "profileImage": "string",
      "programId": "string",
      "referralPage": "string",
      "refund": "string",
      "refundtotal": "string",
      "smsNumber": "string",
      "sourceLocation": "string",
      "spent": "string",
      "state": "string",
      "status": "string",
      "systemSource": "string",
      "timeSinceDla": "string",
      "timezone": "string",
      "title": "string",
      "twitterLink": "https://example.com",
      "uniqueId": "string",
      "unpaidInvoices": "string",
      "updateCampaign": "string",
      "updateSequence": "string",
      "userAgent": "string",
      "visit": "string",
      "website": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `address2` | string |  |
| `affAmount` | string |  |
| `affPaypal` | string |  |
| `affSales` | string |  |
| `bindex` | string |  |
| `birthday` | date |  |
| `bulkMail` | string |  |
| `bulkSms` | string |  |
| `ccExpirationDate` | date |  |
| `ccExpirationMonth` | string |  |
| `ccExpirationYear` | string |  |
| `ccNumber` | string |  |
| `ccType` | string |  |
| `city` | string |  |
| `commish` | string |  |
| `company` | string |  |
| `contactCat` | string |  |
| `country` | string |  |
| `date` | date |  |
| `dla` | date |  |
| `dlm` | date |  |
| `email` | string |  |
| `emailHash` | string |  |
| `f2110` | date |  |
| `facebookLink` | string |  |
| `fax` | string |  |
| `fbc` | string |  |
| `fbGender` | string |  |
| `fbp` | string |  |
| `firstname` | string |  |
| `freferrer` | string |  |
| `gcid` | string |  |
| `gclid` | string |  |
| `grade` | string |  |
| `gsid` | string |  |
| `gsn` | string |  |
| `hasMembership` | string |  |
| `homePhone` | string |  |
| `id` | string |  |
| `importId` | string |  |
| `instagramLink` | string |  |
| `ipAddy` | string |  |
| `ipAddyDisplay` | string |  |
| `lastCurrencyUsed` | string |  |
| `lastInboundSms` | string |  |
| `lastname` | string |  |
| `lCampaign` | string |  |
| `lContent` | string |  |
| `lead` | string |  |
| `liFatId` | string |  |
| `linkedinLink` | string |  |
| `lLeadSource` | string |  |
| `lMedium` | string |  |
| `lreferrer` | string |  |
| `lTerm` | string |  |
| `mrcAmount` | string |  |
| `mrcResult` | string |  |
| `mrcUnpaid` | string |  |
| `mriInvoiceNum` | string |  |
| `mriInvoiceTotal` | string |  |
| `nCampaign` | string |  |
| `nContent` | string |  |
| `nLeadSource` | string |  |
| `nMedia` | string |  |
| `nMedium` | string |  |
| `nTerm` | string |  |
| `numPurchased` | string |  |
| `officePhone` | string |  |
| `owed` | string |  |
| `owner` | string |  |
| `priority` | string |  |
| `profileImage` | string |  |
| `programId` | string |  |
| `referralPage` | string |  |
| `refund` | string |  |
| `refundtotal` | string |  |
| `smsNumber` | string |  |
| `sourceLocation` | string |  |
| `spent` | string |  |
| `state` | string |  |
| `status` | string |  |
| `systemSource` | string |  |
| `timeSinceDla` | string |  |
| `timezone` | string |  |
| `title` | string |  |
| `twitterLink` | string |  |
| `uniqueId` | string |  |
| `unpaidInvoices` | string |  |
| `updateCampaign` | string |  |
| `updateSequence` | string |  |
| `userAgent` | string |  |
| `visit` | string |  |
| `website` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native Ontraport API, this operation is `GET /Contact` (base URL `https://api.ontraport.com/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-specific-contact.md) for the provider-specific parameters and requirements.

