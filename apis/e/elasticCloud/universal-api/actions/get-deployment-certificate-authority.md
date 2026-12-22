# Elastic Cloud: Get Deployment Certificate Authority

Retrieves a deployment certificate authority from Elastic Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/get-deployment-certificate-authority/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Elastic Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/get-deployment-certificate-authority/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deploymentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elasticCloud/actions/get-deployment-certificate-authority/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deploymentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deploymentId` | string | yes | Identifier for the deployment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "publicCertificates": [
        {
          "active": true,
          "metadata": {
            "fingerprint": "string",
            "validFrom": "2026-05-07T12:00:00.000Z",
            "validTo": "2026-05-07T12:00:00.000Z"
          },
          "pem": "string"
        }
      ],
      "recommendedTrustRestriction": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `publicCertificates[].active` | boolean |  |
| `publicCertificates[].metadata.fingerprint` | string |  |
| `publicCertificates[].metadata.validFrom` | date |  |
| `publicCertificates[].metadata.validTo` | date |  |
| `publicCertificates[].pem` | string |  |
| `recommendedTrustRestriction` | string |  |

## Native endpoint

Through the native Elastic Cloud API, this operation is `GET /deployments/:deployment_id/certificate-authority` (base URL `https://api.elastic-cloud.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-deployment-certificate-authority.md) for the provider-specific parameters and requirements.

