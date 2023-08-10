Provides caching guidance when the same API calls are made repeatedly within a given timeframe.

## Plugin instance definition

```json
{
  "name": "CachingGuidancePlugin",
  "enabled": true,
  "pluginPath": "GraphProxyPlugins\\m365-developer-proxy-plugins.dll",
  "configSection": "cachingGuidance"
}
```

## Configuration example

```json
{
  "cachingGuidance": {
    "cacheThresholdSeconds": 5
  }
}
```

## Configuration properties

| Property | Default |
|-----|:-----:|
| CacheThresholdSeconds | 5 |