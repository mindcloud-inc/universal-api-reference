# Doppler Marketing Automation Universal API Authentication

Every Doppler Marketing Automation API request through MindCloud uses a MindCloud API key. The `connectionId` chooses which Doppler Marketing Automation connection runs it.

## How it works

1. [Create a MindCloud account](https://app.mindcloud.co/signup).
2. [Create a MindCloud API key](https://app.mindcloud.co/user/api-keys). Use it as the Bearer token on every request.
3. Open [Connections](https://app.mindcloud.co/credentials) and create your Doppler Marketing Automation connection.
4. Close the connection modal, open the connection’s `•••` menu, and select **Copy Connection ID**.
5. Call any [Doppler Marketing Automation action](README.md#actions-18) with your API key and `connectionId`.

Send the API key as `Authorization: Bearer $MINDCLOUD_API_KEY`. Send every action with `POST` and put `connectionId` in the JSON body. You can omit it when Doppler Marketing Automation has a default connection or only one valid connection.
