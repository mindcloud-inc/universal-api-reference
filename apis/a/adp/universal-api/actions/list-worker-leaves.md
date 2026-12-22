# ADP: List Worker Leaves



```
POST https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-worker-leaves/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ADP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-worker-leaves/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "aoid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-worker-leaves/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "aoid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `aoid` | string | yes | The ADP associate object identifier for the worker whose leave records should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "associateOID": "string",
      "leaves": [
        {
          "effectiveDateTime": "string",
          "leaveAbsence": {
            "expectedEndDateTime": "string",
            "leaveTypeCode": {
              "codeValue": "string"
            },
            "paymentStatusCode": {
              "codeValue": "string"
            },
            "startDateTime": "string"
          },
          "leaveReturn": {
            "returnStatus": {
              "returnStatusCode": {
                "codeValue": "string"
              }
            }
          }
        }
      ],
      "workAssignmentID": "string",
      "workerID": {
        "idValue": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `associateOID` | string |  |
| `leaves[].effectiveDateTime` | string |  |
| `leaves[].leaveAbsence.expectedEndDateTime` | string |  |
| `leaves[].leaveAbsence.leaveTypeCode.codeValue` | string |  |
| `leaves[].leaveAbsence.paymentStatusCode.codeValue` | string |  |
| `leaves[].leaveAbsence.startDateTime` | string |  |
| `leaves[].leaveReturn.returnStatus.returnStatusCode.codeValue` | string |  |
| `workAssignmentID` | string |  |
| `workerID.idValue` | string |  |

## Native endpoint

Through the native ADP API, this operation is `GET hr/v2/workers/:aoid/leaves` (base URL `https://api.adp.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-worker-leaves.md) for the provider-specific parameters and requirements.

