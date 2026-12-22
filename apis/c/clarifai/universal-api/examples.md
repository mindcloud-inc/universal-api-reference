# Clarifai Universal API Examples

These examples use the MindCloud API key and Clarifai connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Public Models

Retrieves public models from Clarifai.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-public-models/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-public-models/run', {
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

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [List Public Models action reference](actions/list-public-models.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clarifai/latest/actions/list-public-models).

## Add Inputs To Dataset

Adds inputs to a dataset in Clarifai.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/add-inputs-to-dataset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "datasetId": "string",
    "dataset_inputs[]": [
      {}
    ],
    "dataset_inputs[].input.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/add-inputs-to-dataset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "datasetId": "string",
      "dataset_inputs[]": [{}],
      "dataset_inputs[].input.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Inputs To Dataset action reference](actions/add-inputs-to-dataset.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clarifai/latest/actions/add-inputs-to-dataset).
