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

| Property | Description | Default |
|----------|-------------|:-------:|
| HeaderLimit | Name of the response header that communicates the rate limiting limit | `RateLimit-Limit` |
| HeaderRemaining | Name of the response header that communicates the remaining number of resources before the reset | `RateLimit-Remaining` |
| HeaderReset | Name of the response header that communicates the time remaining until the reset | `RateLimit-Reset` |
| HeaderRetryAfter | Name of the response header that communicates the retry-after period | `Retry-After` |
| CostPerRequest | How many resources does a request cost | 2 |
| ResetTimeWindowSeconds | How long in seconds until the next reset | 60 |
| WarningThresholdPercent | The percentage of use that's when exceed will start returning rate limiting response headers | 80 |
| RateLimit | Number of resources for a time window | 120 |
| RetryAfterSeconds | Number of seconds to wait before retrying the request when throttled | 5 |

## Command line options

None