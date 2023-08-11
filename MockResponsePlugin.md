Provides the ability to simulate behaviours of APIs that return `Rate-Limit` headers in responses.

## Plugin instance definition

```json
{
  "name": "MockResponsePlugin",
  "enabled": false,
  "pluginPath": "GraphProxyPlugins\\msgraph-developer-proxy-plugins.dll",
  "configSection": "mocksPlugin"
}
```

## Configuration example

```json
{
  "mocksPlugin": {
    "mocksFile": "responses.json"
  }
}
```

## Configuration properties

| Property | Description | Default |
|----------|-------------|:-------:|
| MocksFile| Path to the file containing mock responses | responses.json |

## Command line options

| Name | Description | Default |
|----------|-------------|:-------:|
| `--no-mocks` | Disable loading mock requests |  |
| `--mocks-file` | Path to the file containing mock responses | `url` |