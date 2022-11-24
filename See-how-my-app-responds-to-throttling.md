# What is throttling

When your application connected to Microsoft Graph is used at scale, it can happen that it will be throttled. Throttling is a mechanism used in Microsoft 365 and other cloud services, to ensure service continuity. When servers experience anomalous load, they start sending `429 Too many requests` responses, prompting applications to wait for a period of time before issuing new requests. This gives servers the chance to decrease the load and restore normal operations.

**The best way to help servers restore normal operations, is for applications to stop calling Microsoft Graph for the period specified on the 429 response. If however, applications will keep calling Microsoft Graph, throttling will continue blocking access to data.**

> **Tip:** If you use Microsoft Graph SDKs, your applications automatically back-off when throttled. If you don't use Microsoft Graph SDKs, you need to handle throttling, and other exceptions, yourself.

# How to test if your application handles throttling properly

Typically, testing throttling is hard because it occurs rarely, when Microsoft 365 servers are under heavy load. Using the Graph Developer Proxy, you can mimic throttling responses, and check if your application handles it correctly.

To test your application, start the Graph Developer Proxy, configuring it to respond specifically with throttling responses, intercepting a high percentage of requests:

```sh
msgraph-developer-proxy --allowed-errors 429 --failure-rate 90 --no-mocks
```

Next, run your application, and verify that it doesn't break when it gets 429 responses but waits for the amount of time specified on the response.

> **Tip:** When testing your app, pay attention to the Graph Developer Proxy output. If your application backs-off when throttled, but doesn't wait for the amount of time specified on the requests, you'll see a message similar to `Calling https://graph.microsoft.com/v1.0/endpoint again before waiting for the Retry-After period. Request will be throttled`. This message indicates that your application is not handling throttling correctly and will keep being throttled.