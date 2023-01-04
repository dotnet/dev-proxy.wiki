Graph Developer Proxy comes with several settings that you can use to control how the proxy should run. 

You can configure these settings by defining them in the `appsettings.json` file located in the proxy installation folder. You can also state them as options in the command line when you run the proxy.

The following table describes each setting and its usage.

Setting|Description|Command-line option|Allowed values|Default value
--|--|--|--|--
`port`|Port on which the proxy should listen to traffic|`-p, --port`|integer|`8000`
`failureRate`|Rate of requests to Microsoft Graph between `0` and `100` that the proxy should fail. Set to `0` to pass all requests to Microsoft Graph, and to `100` to fail all requests.|`-f, --failure-rate`|`0..100`|`50`
`noMocks`|Don't use mock responses|`--no-mocks`|`true`, `false`|`false`
`allowedErrors`|List of http status code errors the proxy may produce when failing a request|`--allowed-errors -a`|`429 500 502 503 504 507`|`429 500 502 503 504 507`
`cloud`|Which Microsoft Cloud to use for listening to requests|`-c, --cloud`|As defined in the `cloudHosts` setting|`global`
`cloudHosts`|List of Microsoft Clouds allowed for testing||Key-value pairs of name and host name, eg. `"global": "graph.microsoft.com"`|See the `appsettings.json` file