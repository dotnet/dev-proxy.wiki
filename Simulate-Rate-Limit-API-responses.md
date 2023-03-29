Rate-Limit headers are used in HTTP responses to limit the number of requests that a client can make within a given time period.

The server sends these headers in response to a client’s request to indicate how many requests are allowed and how many requests remain before the limit is reached.

The `RateLimit-Limit` response header field indicates the request-quota associated with the client in the current time-window. 

If the client exceeds that limit, it may not be served.

You can simulate this behaviour by enabling the `RateLimititPlugin` in the [appsettings.json](./App-settings) file.

```json
{
      "name": "RateLimitingPlugin",
      "enabled": false,
      "pluginPath": "GraphProxyPlugins\\msgraph-developer-proxy-plugins.dll"
},
```

Enabling the plugin will load presets to simulate the Rate Limiting behaviours of Microsoft Graph and SharePoint Online APIs.
