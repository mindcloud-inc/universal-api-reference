# Vapi: List Assistants

Retrieves a list of assistants from Vapi.

```
POST https://connect.mindcloud.co/v2/universal/apps/vapi/actions/list-assistants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vapi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vapi/actions/list-assistants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vapi/actions/list-assistants/run', {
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
| `limit` | number | no | This is the maximum number of items to return. Defaults to 100. |
| `createdAtGt` | string | no | This will return items where the createdAt is greater than the specified value. |
| `createdAtLt` | string | no | This will return items where the createdAt is less than the specified value. |
| `createdAtGe` | string | no | This will return items where the createdAt is greater than or equal to the specified value. |
| `createdAtLe` | string | no | This will return items where the createdAt is less than or equal to the specified value. |
| `updatedAtGt` | string | no | This will return items where the updatedAt is greater than the specified value. |
| `updatedAtLt` | string | no | This will return items where the updatedAt is less than the specified value. |
| `updatedAtGe` | string | no | This will return items where the updatedAt is greater than or equal to the specified value. |
| `updatedAtLe` | string | no | This will return items where the updatedAt is less than or equal to the specified value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "analysisPlan": {},
      "artifactPlan": {},
      "backgroundSound": "string",
      "backgroundSpeechDenoisingPlan": {},
      "clientMessages": "string",
      "compliancePlan": {},
      "createdAt": "string",
      "credentialIds": [
        "string"
      ],
      "credentials": [
        {}
      ],
      "endCallMessage": "string",
      "endCallPhrases": [
        "string"
      ],
      "firstMessage": "string",
      "firstMessageInterruptionsEnabled": true,
      "firstMessageMode": "string",
      "hooks": [
        {}
      ],
      "id": "string",
      "keypadInputPlan": {},
      "maxDurationSeconds": 1,
      "metadata": {},
      "model": {},
      "modelOutputInMessagesEnabled": true,
      "monitorPlan": {},
      "name": "Ava Chen",
      "observabilityPlan": {},
      "orgId": "string",
      "server": {},
      "serverMessages": "string",
      "startSpeakingPlan": {},
      "stopSpeakingPlan": {},
      "transcriber": {},
      "transportConfigurations": [
        {}
      ],
      "updatedAt": "string",
      "voice": {},
      "voicemailDetection": {},
      "voicemailMessage": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `analysisPlan` | object |  |
| `artifactPlan` | object |  |
| `backgroundSound` | string |  |
| `backgroundSpeechDenoisingPlan` | object |  |
| `clientMessages` | string | These are the messages that will be sent to your Client SDKs. Default is conversation-update,function-call,hang,model-output,speech-update,status-update,transfer-update,transcript,tool-calls,user-interrupted,voice-input,workflow.node.started,assistant.started. You can check the shape of the messages in ClientMessage schema. |
| `compliancePlan` | object |  |
| `createdAt` | string | This is the ISO 8601 date-time string of when the assistant was created. |
| `credentialIds` | array<string> | These are the credentials that will be used for the assistant calls. By default, all the credentials are available for use in the call but you can provide a subset using this. |
| `credentials` | array<object> | These are dynamic credentials that will be used for the assistant calls. By default, all the credentials are available for use in the call but you can supplement an additional credentials using this. Dynamic credentials override existing credentials. |
| `endCallMessage` | string | This is the message that the assistant will say if it ends the call.  If unspecified, it will hang up without saying anything. |
| `endCallPhrases` | array<string> | This list contains phrases that, if spoken by the assistant, will trigger the call to be hung up. Case insensitive. |
| `firstMessage` | string | This is the first message that the assistant will say. This can also be a URL to a containerized audio file (mp3, wav, etc.).  If unspecified, assistant will wait for user to speak and use the model to respond once they speak. |
| `firstMessageInterruptionsEnabled` | boolean |  |
| `firstMessageMode` | string | This is the mode for the first message. Default is 'assistant-speaks-first'.  Use: - 'assistant-speaks-first' to have the assistant speak first. - 'assistant-waits-for-user' to have the assistant wait for the user to speak first. - 'assistant-speaks-first-with-model-generated-message' to have the assistant speak first with a message generated by the model based on the conversation state. (`assistant.model.messages` at call start, `call.messages` at squad transfer points).  @default 'assistant-speaks-first' |
| `hooks` | array<object> | This is a set of actions that will be performed on certain events. |
| `id` | string | This is the unique identifier for the assistant. |
| `keypadInputPlan` | object |  |
| `maxDurationSeconds` | number | This is the maximum number of seconds that the call will last. When the call reaches this duration, it will be ended.  @default 600 (10 minutes) |
| `metadata` | object | This is for metadata you want to store on the assistant. |
| `model` | object |  |
| `modelOutputInMessagesEnabled` | boolean | This determines whether the model's output is used in conversation history rather than the transcription of assistant's speech.  @default false |
| `monitorPlan` | object |  |
| `name` | string | This is the name of the assistant.  This is required when you want to transfer between assistants in a call. |
| `observabilityPlan` | object |  |
| `orgId` | string | This is the unique identifier for the org that this assistant belongs to. |
| `server` | object |  |
| `serverMessages` | string | These are the messages that will be sent to your Server URL. Default is conversation-update,end-of-call-report,function-call,hang,speech-update,status-update,tool-calls,transfer-destination-request,handoff-destination-request,user-interrupted,assistant.started. You can check the shape of the messages in ServerMessage schema. |
| `startSpeakingPlan` | object |  |
| `stopSpeakingPlan` | object |  |
| `transcriber` | object |  |
| `transportConfigurations` | array<object> | These are the configurations to be passed to the transport providers of assistant's calls, like Twilio. You can store multiple configurations for different transport providers. For a call, only the configuration matching the call transport provider is used. |
| `updatedAt` | string | This is the ISO 8601 date-time string of when the assistant was last updated. |
| `voice` | object |  |
| `voicemailDetection` | object |  |
| `voicemailMessage` | string | This is the message that the assistant will say if the call is forwarded to voicemail.  If unspecified, it will hang up. |

## Native endpoint

Through the native Vapi API, this operation is `GET /assistant` (base URL `https://api.vapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-assistants.md) for the provider-specific parameters and requirements.

