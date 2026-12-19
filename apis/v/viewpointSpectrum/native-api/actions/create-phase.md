# Create Phase with Viewpoint Spectrum

## Endpoint

- **Method:** `POST`
- **Path:** `ws/AddPhase`
- **Base URL:** `{url}:8482/`
- **API:** REST
- **Official documentation:** [Create Phase](https://help.trimble.com/en/spectrum/spectrum/api-web-services/list-of-web-services/accounts-receivable-services/add-customer)

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Content-Type` | `text/xml; charset=utf-8` |

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `Cost_Type` | body | `string` | no |
| `Description` | body | `string` | no |
| `Job_Number` | body | `string` | no |
| `Phase_Code` | body | `string` | no |
| `Status_Code` | body | `string` | no |
| `Price_Method_Code` | body | `string` | no |
