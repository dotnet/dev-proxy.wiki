Using Microsoft Graph APIs is seemingly as simple as issuing a web request. And on a tenant of one, when you're building an application connected to Microsoft Graph, it's sufficient. However, when you deploy your application to production and it'll be used at scale, it also needs to properly handle exceptions, such as throttling.

Handling the different exceptions isn't trivial. First, you have to be aware of the different possible API exceptions. Next, for each exception, you need to know the recommended way to handle it. Then, you have to implement the code to handle these exceptions and verify that it works as intended. This last part is the hardest, because there's no way for you to for Microsoft Graph to respond with specific errors. Not to mention, that none of this work is related to the business logic of your application and the problems it's solving for its customers.

The easiest way to build resilient applications connected to Microsoft Graph is by using Microsoft Graph SDKs. These SDKs are built by Microsoft engineers and implement correct logic for handling exceptions, allowing you to focus on building your application, and lowering the maintenance cost.

If you get to maintain an existing application, one of the things you should do is to check if it uses Microsoft Graph SDKs. To do that start the Graph Developer Proxy without mocking requests:

```sh
msgraph-developer-proxy --no-mocks
```

Next, start your application and use it so that it calls Microsoft Graph. Check the Graph Developer Proxy output in the console. When you see a message similar to `To handle API errors more easily, use the Graph SDK. More info at ...`, it means that the application is not using Microsoft Graph SDKs. By following the displayed URL, you'll get information how to migrate your application's code to use the SDK. While this effort might not be trivial, depending on the scale of your application, it's something that will pay off in the long run, making your application more resilient to service exceptions and delivering a better user experience for your customers.