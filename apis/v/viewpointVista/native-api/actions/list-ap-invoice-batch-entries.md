# List AP Invoice Batch Entries with Viewpoint Vista

## Endpoint

- **Method:** `GET`
- **Path:** `v1/direct/subscribers/:subscriber_code/vista/ap/2/data/inv_batch_entries/cache`
- **Base URL:** `https://api.xchange.trimble.com/connect/`
- **API:** REST
- **Official documentation:** [List AP Invoice Batch Entries](https://direct-api.xchange.trimble.com/reference/get-directsubscriberssubscriber_codevistaap2datainv_batch_entriescache)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `modifiedUTCSince` | query | `string` | no | Enter a UTC timestamp with exactly seven fractional digits, such as 2019-12-11T20:16:58.3419275Z. Results start with the oldest changes. Leave blank to include all cached entries. |
