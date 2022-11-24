Microsoft Graph Developer Proxy allows you to verify that your application, that uses Microsoft Graph, correctly handles errors that can happen when the application is used at scale. With Graph Developer Proxy you can:

- **simulate Microsoft Graph API errors**, to verify that your application handles them gracefully when deployed at scale,
- **mock Microsoft Graph API responses**, to use your application with test data

## Background

API errors are hard to replicate because they occur only in specific circumstances, often when the application is under heavy load. Because developers typically work on their own tenants, they can only verify if their application properly handles errors after the application has been deployed to production and put under heavy load. This makes for a poor developer experience.

With Graph Developer Proxy you can see how your application responds to different errors that could be returned by the API.

You can test your existing applications without any changes, even if you don't have access to their code and they're not using Microsoft Graph SDKs. Graph Developer Proxy registers itself as a proxy on your machine and intercepts all network traffic. It passes through all requests and only responds to requests to the Microsoft Graph API.

## Features

- run on any OS
  - Windows
  - macOS
  - Linux
- simulate different Microsoft Graph API errors
- verify that your application properly handles throttling
- mock Microsoft Graph API responses
- define wildcard paths to serve mocked responses
- mock responses of different types (JSON, binary, etc.)
- configure proxy to your needs, by setting:
  - failure rate
  - port
  - whether to use mock responses or not
  - which Microsoft Cloud to use (public, DoD, etc.)