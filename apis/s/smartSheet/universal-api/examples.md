# Smartsheet Universal API Examples

These examples use the MindCloud API key and Smartsheet connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Row

Retrieves a row from a Smartsheet sheet.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/get-row/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sheetId": 1,
    "rowId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/get-row/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sheetId": 1,
      "rowId": 1
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "accessLevel": "string",
      "cells": [
        {
          "columnId": 1,
          "displayValue": "string",
          "value": "string"
        }
      ],
      "createdAt": "string",
      "expanded": true,
      "id": 1,
      "modifiedAt": "string",
      "rowNumber": 1,
      "sheetId": 1,
      "version": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Row action reference](actions/get-row.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/smartSheet/latest/actions/get-row).

## Copy Rows

Copies rows to another sheet in Smartsheet.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/copy-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sheetId": 1,
    "rowIds[]": [
      1
    ],
    "to": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/copy-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sheetId": 1,
      "rowIds[]": [1],
      "to": {}
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "destinationSheetId": 1,
      "rowMappings": [
        {
          "from": 1,
          "to": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Copy Rows action reference](actions/copy-rows.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/smartSheet/latest/actions/copy-rows).
