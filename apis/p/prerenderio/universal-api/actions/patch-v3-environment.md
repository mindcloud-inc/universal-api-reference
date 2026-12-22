# Prerender.io: Update Environment

Updates environment settings in Prerender.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/patch-v3-environment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prerender.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/patch-v3-environment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/patch-v3-environment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ignoreAllQueryParams` | boolean | no |  |
| `queryParamsWhitelist` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiToken": "string",
      "automaticRecachingPaused": true,
      "cacheFreshness": 1,
      "customRecacheDelay": 1,
      "desktopUserAgent": "string",
      "desktopViewport": "string",
      "enableServiceWorker": true,
      "enforceHttpsProtocol": true,
      "environmentName": "Ava Chen",
      "extractHiddenCss": true,
      "fixHeadTag": true,
      "ignoreAllQueryParams": true,
      "imageLoading": true,
      "minimumBodyLength": 1,
      "mobileOptimizedRendering": true,
      "mobileUserAgent": "string",
      "mobileViewport": "string",
      "onlyServeCacheHits": true,
      "parseShadowDom": true,
      "preCheckStatus": true,
      "prerenderCssLocation": "string",
      "queryParamsWhitelist": true,
      "removeStyleTags": true,
      "removeUrlHash": true,
      "renderingTimeout": 1,
      "renderLocation": "string",
      "retryDirtyRenders": true,
      "retryTimedOutRenders": true,
      "scrollEnabled": true,
      "scrollToBottomAfterPageLoad": true,
      "skipCustomElementsForcePolyfill": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiToken` | string |  |
| `automaticRecachingPaused` | boolean |  |
| `cacheFreshness` | number |  |
| `customRecacheDelay` | number |  |
| `desktopUserAgent` | string |  |
| `desktopViewport` | string |  |
| `enableServiceWorker` | boolean |  |
| `enforceHttpsProtocol` | boolean |  |
| `environmentName` | string |  |
| `extractHiddenCss` | boolean |  |
| `fixHeadTag` | boolean |  |
| `ignoreAllQueryParams` | boolean |  |
| `imageLoading` | boolean |  |
| `minimumBodyLength` | number |  |
| `mobileOptimizedRendering` | boolean |  |
| `mobileUserAgent` | string |  |
| `mobileViewport` | string |  |
| `onlyServeCacheHits` | boolean |  |
| `parseShadowDom` | boolean |  |
| `preCheckStatus` | boolean |  |
| `prerenderCssLocation` | string |  |
| `queryParamsWhitelist` | boolean |  |
| `removeStyleTags` | boolean |  |
| `removeUrlHash` | boolean |  |
| `renderingTimeout` | number |  |
| `renderLocation` | string |  |
| `retryDirtyRenders` | boolean |  |
| `retryTimedOutRenders` | boolean |  |
| `scrollEnabled` | boolean |  |
| `scrollToBottomAfterPageLoad` | boolean |  |
| `skipCustomElementsForcePolyfill` | boolean |  |

## Native endpoint

Through the native Prerender.io API, this operation is `PATCH /v3/environment` (base URL `https://api.prerender.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/patch-v3-environment.md) for the provider-specific parameters and requirements.

