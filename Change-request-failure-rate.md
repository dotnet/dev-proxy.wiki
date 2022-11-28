By default, Graph Developer Proxy will randomly respond with [error codes](./Supported-HTTP-error-status-codes).

In its default configuration, there's a 50% chance that the proxy will intercept a request to Microsoft Graph. 

You can increase or decrease the likelihood to a higher value or lower value by changing the `failure-rate` setting value.

```cmd
msgraph-developer-proxy --no-mocks --failure-rate 80
```