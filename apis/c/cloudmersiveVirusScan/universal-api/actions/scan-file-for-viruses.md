# Cloudmersive Virus Scan: Scan File for Viruses

Scans a file for viruses with Cloudmersive Virus Scan.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveVirusScan/actions/scan-file-for-viruses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Virus Scan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveVirusScan/actions/scan-file-for-viruses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inputFile": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveVirusScan/actions/scan-file-for-viruses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inputFile": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inputFile` | file | yes | Input file to scan for viruses. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CleanResult": true,
      "FoundViruses": [
        {
          "FileName": "Ava Chen",
          "VirusName": "Ava Chen"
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
| `CleanResult` | boolean | True when Cloudmersive found no virus in the scanned file. |
| `FoundViruses` | array<object> | Viruses found in the scanned file, when any are detected. |
| `FoundViruses[].FileName` | string | File name where the virus was found. |
| `FoundViruses[].VirusName` | string | Detected virus or malware name. |

## Native endpoint

Through the native Cloudmersive Virus Scan API, this operation is `POST /virus/scan/file` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scan-file-for-viruses.md) for the provider-specific parameters and requirements.

