# PhantomJsCloud: Run Browser Automation

Runs browser automation in PhantomJsCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomJsCloud/actions/run-browser-automation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomJsCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomJsCloud/actions/run-browser-automation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "overseerScript": "await page.waitForNavigation({waitUntil:\"domcontentloaded\"}); await page.meta.log(await page.content({selector:\"button#dateBtn\",type:\"plainText\"})); page.click(\"button#dateBtn\"); await page.waitForFunction(()=>document.querySelector(\"#demo_result\").textContent.length>0); await page.meta.log(await page.content({selector:\"#demo_result\",type:\"plainText\"}));"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomJsCloud/actions/run-browser-automation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "overseerScript": "await page.waitForNavigation({waitUntil:\"domcontentloaded\"}); await page.meta.log(await page.content({selector:\"button#dateBtn\",type:\"plainText\"})); page.click(\"button#dateBtn\"); await page.waitForFunction(()=>document.querySelector(\"#demo_result\").textContent.length>0); await page.meta.log(await page.content({selector:\"#demo_result\",type:\"plainText\"}));"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | no | Optional starting URL for the automation request. Default: `https://phantomjscloud.com/static-samples/button-click.html`. |
| `overseerScript` | string | yes | The automation script to run in PhantomJsCloud. Default: `await page.waitForNavigation({waitUntil:\"domcontentloaded\"}); await page.meta.log(await page.content({selector:\"button#dateBtn\",type:\"plainText\"})); page.click(\"button#dateBtn\"); await page.waitForFunction(()=>document.querySelector(\"#demo_result\").textContent.length>0); await page.meta.log(await page.content({selector:\"#demo_result\",type:\"plainText\"}));`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": [
        {}
      ],
      "logs": [
        {
          "time": "2026-05-07T12:00:00.000Z",
          "value": "string"
        }
      ],
      "renders": [
        {}
      ],
      "storage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | array<object> | Automation error entries. |
| `logs` | array<object> | Automation log entries. |
| `logs[].time` | date | Timestamp for one automation log entry. |
| `logs[].value` | string | Logged output value. |
| `renders` | array<object> | Rendered output entries captured during automation. |
| `storage` | object | Stored automation key-value output. |

## Native endpoint

Through the native PhantomJsCloud API, this operation is `POST /:apiKey/` (base URL `https://phantomjscloud.com/api/browser/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-browser-automation.md) for the provider-specific parameters and requirements.

