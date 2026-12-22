# Zillow MLS Data: Get member (OData)

Retrieves a member record from Zillow MLS Data using OData.

```
POST https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-member-o-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zillow MLS Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-member-o-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "string",
    "memberKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-member-o-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset": "string",
      "memberKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataset` | string | yes | Bridge dataset code that contains the OData member. |
| `memberKey` | string | yes | OData member identifier from Bridge. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BridgeModificationTimestamp": "2026-05-07T12:00:00.000Z",
      "JobTitle": "string",
      "MemberCity": "string",
      "MemberFirstName": "Ava",
      "MemberFullName": "Ava Chen",
      "MemberKey": "string",
      "MemberLastName": "Chen",
      "MemberMlsId": "string",
      "MemberMobilePhone": "string",
      "MemberOfficePhone": "string",
      "MemberStateOrProvince": "string",
      "MemberStatus": "string",
      "MemberType": "string",
      "ModificationTimestamp": "2026-05-07T12:00:00.000Z",
      "OfficeKey": "string",
      "OfficeName": "Ava Chen",
      "OriginatingSystemName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BridgeModificationTimestamp` | date | Last Bridge-side modification timestamp. |
| `JobTitle` | string | Member job title. |
| `MemberCity` | string | Member city. |
| `MemberFirstName` | string | Member first name. |
| `MemberFullName` | string | Member full name. |
| `MemberKey` | string | Primary member key. |
| `MemberLastName` | string | Member last name. |
| `MemberMlsId` | string | MLS member identifier. |
| `MemberMobilePhone` | string | Member mobile phone. |
| `MemberOfficePhone` | string | Member office phone. |
| `MemberStateOrProvince` | string | Member state or province. |
| `MemberStatus` | string | Member status. |
| `MemberType` | string | Member type. |
| `ModificationTimestamp` | date | Last member modification timestamp. |
| `OfficeKey` | string | Associated office key. |
| `OfficeName` | string | Associated office name. |
| `OriginatingSystemName` | string | Originating system name. |

## Native endpoint

Through the native Zillow MLS Data API, this operation is `GET /OData/:dataset/Members(':memberKey')` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member-o-data.md) for the provider-specific parameters and requirements.

