Provides the ability to simulate behaviours of APIs that return `Rate-Limit` headers in responses.

## Plugin instance definition

```json
{
      "name": "RateLimitingPlugin",
      "enabled": false,
      "pluginPath": "GraphProxyPlugins\\msgraph-developer-proxy-plugins.dll",
      "configSection": "rateLimiting"
}
```

## Configuration example

```json
{
  "rateLimiting": {
    "costPerRequest": 1,
    "rateLimit": 40,
    "retryAfterSeconds": 20 
  }
}
```

## Configuration properties

| Property | Default |
|-----|:-----:|
| HeaderLimit | `RateLimit-Limit` |
| HeaderRemaining | `RateLimit-Remaining` |
| HeaderReset | `RateLimit-Reset` |
| HeaderRetryAfter | `Retry-After` |
| CostPerRequest | 2 |
| ResetTimeWindowSeconds | 60 |
| WarningThresholdPercent | 80 |
| RateLimit | 120 |
| RetryAfterSeconds | 5 |