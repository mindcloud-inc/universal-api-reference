# Mx Toolbox: Lookup DKIM Record



```
POST https://connect.mindcloud.co/v2/universal/apps/mxToolbox/actions/lookup-dkim-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mx Toolbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mxToolbox/actions/lookup-dkim-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recordName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mxToolbox/actions/lookup-dkim-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recordName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordName` | string | yes | Provide either domain:selector or selector._domainkey.domain. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "argumentType": "string",
      "command": "string",
      "commandArgument": "string",
      "errors": [
        {}
      ],
      "failed": [
        {}
      ],
      "hasSubscriptions": true,
      "information": [
        {}
      ],
      "isEndpoint": true,
      "isError": true,
      "passed": [
        {}
      ],
      "relatedLookups": [
        {}
      ],
      "reportingNameServer": "Ava Chen",
      "resourceRecordType": 1,
      "timeouts": [
        {}
      ],
      "timeRecorded": "2026-05-07T12:00:00.000Z",
      "timeToComplete": "string",
      "transcript": [
        {}
      ],
      "uid": "string",
      "warnings": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `argumentType` | string | Input type classified by MxToolbox. |
| `command` | string | Lookup command that handled the request. |
| `commandArgument` | string | Final lookup input sent to the provider. |
| `errors` | array<object> | Error entries returned by MxToolbox. |
| `failed` | array<object> | Failed checks returned by MxToolbox. |
| `hasSubscriptions` | boolean | Whether the target already has monitor subscriptions. |
| `information` | array<object> | Primary lookup result rows returned by MxToolbox. |
| `isEndpoint` | boolean | Whether the result refers to a direct endpoint target. |
| `isError` | boolean | Whether the lookup returned an error state. |
| `passed` | array<object> | Passing checks returned by MxToolbox. |
| `relatedLookups` | array<object> | Related MxToolbox lookups suggested by the provider. |
| `reportingNameServer` | string | Authoritative server reported by the lookup when available. |
| `resourceRecordType` | number | DNS record type identifier when available. |
| `timeouts` | array<object> | Timeout entries returned by MxToolbox. |
| `timeRecorded` | date | Provider timestamp for the lookup result. |
| `timeToComplete` | string | Provider-reported lookup duration in milliseconds. |
| `transcript` | array<object> | Diagnostic transcript from the provider. |
| `uid` | string | Provider request identifier when present. |
| `warnings` | array<object> | Warning checks returned by MxToolbox. |

## Native endpoint

Through the native Mx Toolbox API, this operation is `GET /lookup/dkim` (base URL `https://api.mxtoolbox.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-dkim-record.md) for the provider-specific parameters and requirements.

