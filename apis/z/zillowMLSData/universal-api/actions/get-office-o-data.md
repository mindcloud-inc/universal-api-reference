# Zillow MLS Data: Get office (OData)

Retrieves an office record from Zillow MLS Data using OData.

```
POST https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-office-o-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zillow MLS Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-office-o-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "string",
    "officeKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-office-o-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset": "string",
      "officeKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataset` | string | yes | Bridge dataset code that contains the OData office. |
| `officeKey` | string | yes | OData office identifier from Bridge. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BridgeModificationTimestamp": "2026-05-07T12:00:00.000Z",
      "FranchiseAffiliation": "string",
      "ModificationTimestamp": "2026-05-07T12:00:00.000Z",
      "OfficeAddress1": "string",
      "OfficeBranchType": "string",
      "OfficeCity": "string",
      "OfficeEmail": "ava@example.com",
      "OfficeKey": "string",
      "OfficeMlsId": "string",
      "OfficeName": "Ava Chen",
      "OfficePhone": "string",
      "OfficePostalCode": "string",
      "OfficeStateOrProvince": "string",
      "OfficeStatus": "string",
      "OfficeType": "string",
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
| `FranchiseAffiliation` | string | Office franchise affiliation. |
| `ModificationTimestamp` | date | Last office modification timestamp. |
| `OfficeAddress1` | string | Office street address. |
| `OfficeBranchType` | string | Office branch type. |
| `OfficeCity` | string | Office city. |
| `OfficeEmail` | string | Office email address. |
| `OfficeKey` | string | Primary office key. |
| `OfficeMlsId` | string | MLS office identifier. |
| `OfficeName` | string | Office name. |
| `OfficePhone` | string | Office phone number. |
| `OfficePostalCode` | string | Office postal code. |
| `OfficeStateOrProvince` | string | Office state or province. |
| `OfficeStatus` | string | Office status. |
| `OfficeType` | string | Office type. |
| `OriginatingSystemName` | string | Originating system name. |

## Native endpoint

Through the native Zillow MLS Data API, this operation is `GET /OData/:dataset/Offices(':officeKey')` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-office-o-data.md) for the provider-specific parameters and requirements.

