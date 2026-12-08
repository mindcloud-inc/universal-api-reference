# Xcelerator: Get Label



```
GET https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-label
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Xcelerator `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-label?connectionId=$CONNECTION_ID&orderTrackingId=string" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "orderTrackingId": "string"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-label?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderTrackingId` | string | yes | OrderTrackingID that the label will be generated for |
| `labelType` | string | no | Return label file type. Current valid file types: PDF (Default), PNG, ZPL, ZPL_ONLINE (use the custom label) |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Xcelerator API returns.

## Native endpoint

Through the native Xcelerator API, this operation is `GET v1/Label/GetLabel` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-label.md) for the provider-specific parameters and requirements.

