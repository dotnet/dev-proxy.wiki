By default, Graph Developer Proxy will randomly respond with 429, 500, 502, 503, 504, or 507 errors.

In its default configuration, there's a 50% chance that the proxy will intercept a request to Microsoft Graph. 

You can increase the likelihood to a higher value using the `--failure-rate` option, eg.:

```cmd
msgraph-developer-proxy --no-mocks --failure-rate 80
```