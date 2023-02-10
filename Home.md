## Build with Microsoft Graph. Reliably

Microsoft Graph Developer Proxy is a command line tool that simulates real world behaviours of Microsoft Graph and other APIs, locally.

Microsoft Graph Developer Proxy aims to provide a better way to test applications that use Microsoft Graph and other APIs. Using the proxy to simulate errors, mock responses and demonstrate behaviours like throttling, developers can identify and fix issues in their code early in the development cycle before they reach production.

[Get started](./Get-started). **Tutorials**. A hands-on introduction to Microsoft Graph Developer Proxy for developers.

[How-to](./How-to-guides). **Step-by-step guides**. Covers key tasks and operations, and solutions to common problems.

[Reference](./Technical-reference). **Technical reference**. Covers tools, components, commands and resources.

[Background](./Background-information). **Explanation**. Clarification and discussion of key topics.

### Index

* [Get started](./Get-started)
  * [Installation](./Installation)
    * [Download latest Microsoft Graph Developer Proxy release](./Installation#%EF%B8%8F-download-latest-microsoft-graph-developer-proxy-release)
    * [Make Microsoft Graph Developer Proxy globally available](./Installation#-make-microsoft-graph-developer-proxy-globally-available)
    * [Additional configuration for macOS](./Installation#-additional-configuration-for-macos)
  * [Test a sample app with Microsoft Graph Developer Proxy](./Test-a-sample-app-with-Microsoft-Graph-Developer-Proxy)
    * [Before you begin](./Using-the-Microsoft-Graph-Developer-Proxy-for-the-first-time#-before-you-begin)
    * [Clone the sample app](./Using-the-Microsoft-Graph-Developer-Proxy-for-the-first-time#-clone-the-sample-app)
    * [Start the proxy for the first time](./Using-the-Microsoft-Graph-Developer-Proxy-for-the-first-time#-start-the-proxy-for-the-first-time)
    * [Launch the sample app](./Using-the-Microsoft-Graph-Developer-Proxy-for-the-first-time#-launch-the-sample-app)
    * [Test the sample app](./Using-the-Microsoft-Graph-Developer-Proxy-for-the-first-time#-test-the-sample-app)
    * [Show help and usage information](./Using-the-Microsoft-Graph-Developer-Proxy-for-the-first-time#-show-help-and-usage-information)
    * [Stop the proxy process safely](./Using-the-Microsoft-Graph-Developer-Proxy-for-the-first-time#-stop-the-proxy-process-safely)
  * [Uninstall](./Uninstall)
* [How-to guides](./How-to-guides)
  * [Get help and support](./Get-help-and-support)
  * [Mock responses](./How-to-guides#mock-responses)
    * [Mock responses](./Mock-responses)
    * [Mock responses that return binary data](./Mock-responses-that-return-binary-data)
    * [Mock multiple responses to the same endpoint](./Mock-multiple-responses-to-the-same-endpoint)
    * [Change mocks file](./Change-mocks-file)
  * [Simulate errors](./How-to-guides#simulate-errors)
    * [Test that my application handles HTTP errors properly](./Test-that-my-application-handles-HTTP-errors-properly)
    * [Change request failure rate](./Change-request-failure-rate)
  * [Simulate behaviours](./How-to-guides#simulate-behaviours)
    * [Test that my application handles throttling properly](./Test-that-my-application-handles-throttling-properly)
  * [Improve my app](./How-to-guides#improve-my-app)
    * [Update my application code to use Microsoft Graph JavaScript SDK](./Update-my-application-code-to-use-Microsoft-Graph-JavaScript-SDK)
      * [Migrate from fetch to the Graph JavaScript SDK](https://github.com/microsoftgraph/msgraph-developer-proxy/wiki/Update-my-application-code-to-use-Microsoft-Graph-JavaScript-SDK#migrate-from-fetch-to-the-graph-javascript-sdk)
      * [Handle API errors](https://github.com/microsoftgraph/msgraph-developer-proxy/wiki/Update-my-application-code-to-use-Microsoft-Graph-JavaScript-SDK#handle-api-errors)
  * [Change settings](./How-to-guides#proxy-settings)
    * [Change console output to use icons](./Change-console-output-to-use-icons)
      * [ASCII icons](./Change-console-output-to-use-icons#ascii-icons)
      * [NerdFont icons](./Change-console-output-to-use-icons#nerdfont-icons-icons)
    * [Change logging level](./Change-logging-level)
  * [Common problems](./How-to-guides#common-problems)
    * [Why is my internet connection not working after using the proxy?](./Why-is-my-internet-connection-not-working-after-using-the-proxy%3F)
    * [Why do I keep getting 429 responses?](./Why-do-I-keep-getting-429-responses%3F)
    * [Why do all requests fail with gateway timeout?](./Why-do-all-requests-fail-with-gateway-timeout%3F)
* [Technical reference](./Technical-reference)
  * [App settings](./App-settings)
  * [Proxy settings](./Proxy-settings)
  * [Console output text labels](./Console-output-text-labels)
  * [Console ouput ASCII icons](./Console-output-ASCII-icons)
  * [Response object](./Response-object)
  * [Supported HTTP error status codes](./Supported-HTTP-error-status-codes)
* [Background information](./Background-information)
  * [What is throttling?](./What-is-throttling%3F)
  * [Does Microsoft Graph Developer Proxy upload any data to Microsoft?](./Does-Microsoft-Graph-Developer-Proxy-upload-any-data-to-Microsoft%3F)
  * [Plugin Architecture](./Plugin-Architecture)
