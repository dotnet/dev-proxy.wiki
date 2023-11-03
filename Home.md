Simulate real world behaviours of Microsoft Graph and other APIs.

Microsoft 365 Developer Proxy is a command line tool that aims to provide a better way to test applications.

Use the proxy to:

- Simulate errors.
- Mock responses.
- Simulate throttling.

Identify and fix issues in your code early, before they reach production.

[Get started](./Get-started). **Tutorials**. A hands-on introduction to Microsoft 365 Developer Proxy.

[How-to](./How-to-guides). **Step-by-step guides**. Covers key tasks and operations, and solutions to common problems.

[Reference](./Technical-reference). **Technical reference**. Covers tools, components, commands and resources.

[Background](./Background-information). **Explanation**. Clarification and discussion of key topics.

### Index

- [Get started](./Get-started)
  - [Installation](./Installation)
    - [Download latest release](./Installation#download-latest-release)
    - [Make the proxy globally available](./Installation#make-the-proxy-globally-available)
  - [Using the proxy for the first time](./Using-the-proxy-for-the-first-time)
    - [Start the proxy](./Using-the-proxy-for-the-first-time#1-start-the-proxy)
    - [Stop the proxy safely](./Using-the-proxy-for-the-first-time#2-stop-the-proxy-safely)
    - [Test from command line](./Using-the-proxy-for-the-first-time#3-test-from-command-line)
    - [Intercept requests from any API](./Using-the-proxy-for-the-first-time#4-intercept-requests-from-any-api)
    - [Show help and usage information](./Using-the-proxy-for-the-first-time#5-show-help-and-usage-information)
  - [Test a sample app with Microsoft 365 Developer Proxy](./Test-a-JavaScript-client-side-web-application)
    - [Before you begin](./Test-a-JavaScript-client-side-web-application#before-you-begin)
    - [Clone and configure the sample app](./Test-a-JavaScript-client-side-web-application#1-clone-and-configure-the-sample-app)
    - [Launch the sample app](./Test-a-JavaScript-client-side-web-application#3-launch-the-sample-app)
    - [Test the sample app](./Test-a-JavaScript-client-side-web-application#4-test-the-sample-app)
    - [Stop the proxy](./Test-a-JavaScript-client-side-web-application#5-stop-the-proxy)
- [How-to guides](./How-to-guides)
  - [Get help and support](./Get-help-and-support)
  - [Monitor requests](./How-to-guides#monitor-requests)
    - [Monitor requests from specific processes](./Monitor-requests-from-specific-processes)
    - [Exclude a URL](./Exclude-a-URL)
  - [Mock responses](./How-to-guides#mock-responses)
    - [Mock responses](./Mock-responses)
    - [Mock n-th request](./Mock-nth-request)
    - [Mock responses that return binary data](./Mock-responses-that-return-binary-data)
    - [Mock multiple responses to the same endpoint](./Mock-multiple-responses-to-the-same-endpoint)
    - [Change mocks file](./Change-mocks-file)
  - [Simulate errors](./How-to-guides#simulate-errors)
    - [Test my app with random errors](./Test-my-app-with-random-errors)
    - [Test that my application handles HTTP errors properly](./Test-that-my-application-handles-HTTP-errors-properly)
    - [Change request failure rate](./Change-request-failure-rate)
    - [Simulate errors from non Microsoft 365 APIs](./Simulate-errors-from-non-Microsoft-365-APIs)
  - [Simulate behaviours](./How-to-guides#simulate-behaviors)
    - [Test that my application handles HTTP errors properly](./Test-that-my-application-handles-throttling-properly)
    - [Simulate Rate-Limit API responses](./Simulate-Rate-Limit-API-errors)
    - [Simulate slow API responses](./Simulate-slow-API-responses)
  - [Presets](./How-to-guides#presets)
    - [Use preset configurations](./Use-preset-configurations)
  - [Record](./How-to-guides#record)
    - [Record and export proxy activity](./Record-and-export-proxy-activity)
    - [Detect minimal Microsoft Graph API permissions](./Detect-minimal-Microsoft-Graph-API-permissions)
    - [Check if you are using excessive Microsoft Graph API permissions](./Check-if-you-are-using-excessive-Microsoft-Graph-API-permissions)
  - [Improve my app](./How-to-guides#improve-my-app)
    - [Update my application code to use Microsoft Graph JavaScript SDK](./Update-my-application-code-to-use-Microsoft-Graph-JavaScript-SDK)
      - [Migrate from fetch to the Graph JavaScript SDK](./Update-my-application-code-to-use-Microsoft-Graph-JavaScript-SDK#migrate-from-fetch-to-the-graph-javascript-sdk)
      - [Handle API errors](./Update-my-application-code-to-use-Microsoft-Graph-JavaScript-SDK#handle-api-errors)
  - [Change settings](./How-to-guides#proxy-settings)
    - [Change console output to use icons](./Change-console-output-to-use-icons)
      - [ASCII icons](./Change-console-output-to-use-icons#ascii-icons)
      - [NerdFont icons](./Change-console-output-to-use-icons#nerdfont-icons-icons)
    - [Change logging level](./Change-logging-level)
    - [Clear the output](./Clear-the-output)
    - [Refresh local Microsoft Graph database](./Refresh-local-Microsoft-Graph-database)
  - [Common problems](./How-to-guides#common-problems)
    - [Why is my internet connection not working after using the proxy](./Why-is-my-internet-connection-not-working-after-using-the-proxy)
    - [Why do I keep getting 429 responses](./Why-do-I-keep-getting-429-responses)
    - [Why do all requests fail with gateway timeout](./Why-do-all-requests-fail-with-gateway-timeout)
    - [Why is proxy not mocking my binary response](./Why-is-proxy-not-mocking-my-binary-response)
    - [Why is proxy not intercepting requests from my .NET 4.8 app](./Why-is-proxy-not-intercepting-requests-from-my-.net-4.8-app)
    - [Why is the proxy saying that an option is unknown](./Why-is-the-proxy-saying-that-an-option-is-unknown)
    - [The type initializer for 'Microsoft.Data.Sqlite.SqliteConnection' threw an exception](./The-type-initializer-for-'Microsoft.Data.Sqlite.SqliteConnection'-threw-an-exception)
    - [Why are random errors not thrown when using mocks](./Why-are-random-errors-not-thrown-when-using-mocks)
    - [Uninstall](./Uninstall)
- [Technical reference](./Technical-reference)
  - [m365proxyrc](./m365proxyrc)
  - [Proxy settings](./Proxy-settings)
  - [Console output text labels](./Console-output-text-labels)
  - [Console output ASCII icons](./Console-output-ASCII-icons)
  - [Response object](./Response-object)
  - [Supported HTTP error status codes](./Supported-HTTP-error-status-codes)
  - [Keyboard shortcuts](./Keyboard-shortcuts)
  - [CachingGuidancePlugin](./CachingGuidancePlugin)
  - [ExecutionSummaryPlugin](./ExecutionSummaryPlugin)
  - [GenericRandomErrorPlugin](./GenericRandomErrorPlugin)
  - [GraphBetaSupportGuidancePlugin](./GraphBetaSupportGuidancePlugin)
  - [GraphClientRequestIdGuidancePlugin](./GraphClientRequestIdGuidancePlugin)
  - [GraphRandomErrorPlugin](./GraphRandomErrorPlugin)
  - [GraphSdkGuidancePlugin](./GraphSdkGuidancePlugin)
  - [GraphSelectGuidancePlugin](./GraphSelectGuidancePlugin)
  - [MinimalPermissionsGuidancePlugin](./MinimalPermissionsGuidancePlugin)
  - [MinimalPermissionsPlugin](./MinimalPermissionsPlugin)
  - [MockResponsePlugin](./MockResponsePlugin)
  - [ODataPagingGuidancePlugin](./ODataPagingGuidancePlugin)
  - [RateLimitingPlugin](./RateLimitingPlugin)
  - [RetryAfterPlugin](./RetryAfterPlugin)
  - [LatencyPlugin](./LatencyPlugin)
  - [GraphMockResponsePlugin](./GraphMockResponsePlugin)
- [Background information](./Background-information)
  - [What is throttling](./What-is-throttling)
  - [Does Microsoft 365 Developer Proxy upload any data to Microsoft](./Does-Microsoft-365-Developer-Proxy-upload-any-data-to-Microsoft)
  - [Plugin architecture](./Plugin-architecture)
  - [How does proxy resolve relative paths?](./Resolve-relative-paths)
