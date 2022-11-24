When applications use Microsoft Graph and other cloud services, it can happen, that these APIs are temporarily unavailable. It's important, that applications consider such scenario and handle exceptions properly.

Testing exceptions in APIs you don't manage is hard, because it's hard to make the API return a specific response. Using Graph Developer Proxy, you can mimic erroneous responses from Microsoft Graph and test your application to see that it handles these errors properly.

To test your application, start the Graph Developer Proxy:

```sh
msgraph-developer-proxy --no-mocks
```

By default, Graph Developer Proxy will randomly respond with 429, 500, 502, 503, 504, or 507 errors. In its default configuration, there's a 50% chance that the proxy will intercept a request to Microsoft Graph. You can increase the likelihood to a higher value using the `--failure-rate` option, eg.:

```sh
msgraph-developer-proxy --no-mocks --failure-rate 80
```

After starting the proxy, run your application and see how it responds to the different errors.