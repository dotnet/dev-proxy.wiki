Provides the ability to fail requests to Microsoft Graph with random errors.

## Plugin instance definition

```json
{
  "name": "GraphRandomErrorPlugin",
  "enabled": false,
  "pluginPath": "GraphProxyPlugins\\msgraph-developer-proxy-plugins.dll",
  "configSection": "graphRandomErrorsPlugin"
}
```

## Configuration example

```json
{
  "graphRandomErrorsPlugin": {
    "allowedErrors": [ 429, 500, 502, 503, 504, 507 ]
  }
}
```

## Configuration properties

| Property | Description | Default |
|----------|-------------|:-------:|
| AllowedErrors | Array of [supported HTTP status codes](./Supported-HTTP-error-status-codes) that can be used to fail requests to Microsoft Graph. | `[ ]` |
