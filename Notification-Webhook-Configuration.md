# Overview

This document outlines the technical details for configuring the Notification Webhook feature in the Adstter software. This feature allows users to receive real-time notifications when a device requires synchronization. By specifying a URL for the webhook, the platform will automatically send a POST request to that URL with relevant payload data.

# Configuration steps

1. Login to Adstter Platform
2. Navigate to the devices screen
3. Click on Edit to Edit the device configuration
4. On the Edit page, click on Advanced configuration
5. You will see a field named Notification webhook

<img width="977" alt="image" src="https://github.com/adstter/api_documentation/assets/4163099/9072a1ef-512b-4a78-85a4-9da57708eafa">

6. Enter an URL
7. Click Save

# Testing the notification webhook

To test the notification webhook, you can configure a webhook from https://webhook.site/

1. Enter https://webhook.site/
2. Copy your unique URL
<img width="972" alt="image" src="https://github.com/adstter/api_documentation/assets/4163099/b93ef603-4b69-4dc2-a81f-d943cca331d4"> <br/>
3. Paste it on the field
<img width="1024" alt="image" src="https://github.com/adstter/api_documentation/assets/4163099/6930d416-1dd4-4ee9-ae5b-1c6e6b436658"> <br/>
4. Save the device
5. You can click on the button "sync" to force the syncronization
<img width="1727" alt="image" src="https://github.com/adstter/api_documentation/assets/4163099/0b4c05d2-cf3b-4368-89a9-112d4f20ad3c"> <br/>
6. Verify the call has been made to the webhook <br/>
<img width="527" alt="image" src="https://github.com/adstter/api_documentation/assets/4163099/9c84b28b-a38c-48df-b3b3-9e0e1f4730ef"> <br/>

# Payload Format

When a device requires synchronization, a POST request will be sent to the specified URL with the following JSON payload

```json
{
  "device": "deviceId",
  "matchingKey": "matchingKey"
}
```

## Payload Parameters

* device: This is the Adstter internal device ID.
* matchingKey: This is a custom ID configured by the client. It could be any unique identifier like a serial number.

# Example with cURL

A sample CURL command to simulate the webhook notification can be found below:

```bash
curl -X POST "https://your-webhook-url.com/endpoint" \
     -H "Content-Type: application/json" \
     -d '{
           "device": "deviceId123",
           "matchingKey": "customId456"
         }'
```

# Security Considerations

* Ensure the endpoint receiving the webhook is secured via HTTPS to protect the data being transmitted.
* Optionally, implement authentication on the receiving endpoint for additional security.

# Troubleshooting

1. Not receiving notifications:
  * Make sure the URL is correct.
  * Verify that your endpoint is up and running.
2. Invalid payload data:
  * Verify the data structure of the payload and ensure it is matching with the expected format.
3. Connection errors:
  * Check your network connection and firewall settings.

# FAQs
1. Can I change the Webhook URL later?
* Yes, you can update the URL in the Webhook Configuration section and save it.
2. What happens if my endpoint is down?
* Notifications will be lost. It's crucial to maintain high availability for the receiving endpoint.
