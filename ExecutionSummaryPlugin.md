Provides the ability to record activity of requests that pass through proxy and generate a summary report from that activity.

## Plugin instance definition

```json
{
  "name": "ExecutionSummaryPlugin",
  "enabled": false,
  "pluginPath": "GraphProxyPlugins\\msgraph-developer-proxy-plugins.dll",
  "configSection": "executionSummaryPlugin"
}
```

## Configuration example

```json
{
  "executionSummaryPlugin": {
    "groupBy": "url"
  }
}
```

## Configuration properties

| Property | Description | Default |
|----------|-------------|:-------:|
| FilePath | Path to the file which the summary report will be created | No default | 
| GroupBy | Determines whether the activity in the summary report is grouped by `url` or `messageType` | `url` |

