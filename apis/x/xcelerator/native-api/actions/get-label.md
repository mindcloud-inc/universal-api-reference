# Get Label with Xcelerator

## Endpoint

- **Method:** `GET`
- **Path:** `v1/Label/GetLabel`
- **Base URL:** `{baseURL}/Axis/`

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orderTrackingId` | query | `string` | yes | OrderTrackingID that the label will be generated for |
| `labelType` | query | `string` | no | Return label file type. Current valid file types: PDF (Default), PNG, ZPL, ZPL_ONLINE (use the custom label) |
