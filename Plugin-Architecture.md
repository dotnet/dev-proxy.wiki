In v0.4, we refactored the Microsoft Graph Developer Proxy to use a Plugin based architecture.

A plugin is a piece of code (DLL) that determines proxy behaviour. The proxy executes the plugin code at runtime. Developers can write custom plugins to provide behaviours of their own custom APIs.

The [appsettings.json](./App-settings) file contains the plugin configuration.

There are currently, two types of plugins, configuration, and API.

By default, there are four configuration plugins provided:

- **MockResponsePlugin**, provides the ability to respond to requests with a mocked response.
- **RandomErrorPlugin**, provides the ability to fail requests. It returns a random error response from a list of [supported HTTP codes](./Supported-HTTP-error-status-codes).
- **ODataPagingGuidancePlugin**, provides guidance when paging URLs are created manually instead of using the API response.
- **ExecutionSummaryPlugin**, provides the ability to export proxy activity to a summary report.

Example configuration of the `MockResponsePlugin`:

```json
{
    "name": "MockResponsePlugin",
    "pluginPath": "GraphProxyPlugins\\msgraph-developer-proxy-plugins.dll",
    "configSection": "mocksPlugin",
    "disabled": false
}
```

The `configSection` takes a reference to a configuration object. The `mocksPlugin` object describes the name of the file containing mocked responses.

```json
"mocksPlugin": {
    "mocksFile": "responses.json"
}
```

By default, there are four Microsoft Graph API plugins provided:

- **GraphRandomErrorPlugin**, provides random error responses for Microsoft Graph.
- **GraphSelectGuidancePlugin**, provides guidance when the `$select` query-string parameter is not used on a GET request.
- **GraphBetaSupportGuidancePlugin**, provides guidance when a Microsoft Graph v1.0 endpoint is not used.
- **GraphSdkGuidancePlugin**, provides guidance when a Microsoft Graph SDK is not used.

Example configuration of the `GraphSelectGuidancePlugin`:

```json
{
    "name": "GraphBetaSupportGuidancePlugin",
    "pluginPath": "GraphProxyPlugins\\msgraph-developer-proxy-plugins.dll",
    "urlsToWatch": [
        "https://graph.microsoft.com/beta/*",
        "https://graph.microsoft.us/beta/*",
        "https://dod-graph.microsoft.us/beta/*",
        "https://microsoftgraph.chinacloudapi.cn/beta/*"
    ],
    "disabled": false
}
```

By default, plugins will watch requests made to URLs in the global `urlsToWatch` array. But, each plugin can override this list for their own needs.  In the above example, the `GraphBetaSupportGuidancePlugin` will only watch on Microsoft Graph Beta endpoint URLs.
