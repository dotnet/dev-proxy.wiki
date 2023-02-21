This is a step-by-step introduction intended for beginners.

In this tutorial you will learn how to use the Microsoft Graph Developer Proxy for the first time.

***

## First run

Depending on your operating system you will have different first run behaviours.

Expand the relevant section and follow the steps to run the proxy for the first time.

<details>
  <summary>Windows 11</summary>

1. **Start the proxy**. Open a shell prompt. Enter `msgraph-developer-proxy` and press <kbd>Enter</kbd>.
2. **Trust cerfificate**. The proxy will install a certificate called `Titanium Root Certificate Authority`. A warning will show. Select `Yes` to confirm that you want to install the certificate. The proxy uses this certificate to decrypt HTTPS traffic sent from your machine.
3. **Allow firewall access**. Windows Defender Firewall will block the proxy. A warning will show. Select `Allow access` button to allow traffic through the firewall.

The terminal will display the following output:

```cmd
Configuring proxy for cloud global - graph.microsoft.com
Listening on 'ExplicitProxyEndPoint' endpoint at Ip 0.0.0.0 and port: 8000
Set endpoint at Ip 0.0.0.0 and port: 8000 as System HTTP Proxy
Set endpoint at Ip 0.0.0.0 and port: 8000 as System HTTPS Proxy
Press Ctrl + C to stop the Microsoft Graph Developer Proxy
```

Every time you start the proxy it is registered as a system wide proxy and is de-registered when you stop the proxy using <kbd>Ctrl</kbd> + <kbd>C</kbd>. Closing the shell prompt with stopping the proxy correctly can cause issues. See Common problems https://github.com/microsoftgraph/msgraph-developer-proxy/wiki/How-to-guides#common-problems
</details>

<details>
  <summary>macOS</summary>

1. **Trust the application**. macOS includes a security technology called [Gatekeeper](https://support.apple.com/en-gb/guide/security/sec5599b66df/web), which is designed to help ensure that only trusted software runs on a user’s Mac. As the current release is not signed by a verified developer, it will block the proxy from starting. Open the `msgraph-developer-proxy folder` in Finder. Press <kbd>ctrl</kbd> and click the `msgraph-developer-proxy` executable. Choose `Open` from the menu, and then click `Open` in the dialog that appears. Enter your admin name and password to open the app.
2. **Accept incoming connections**. A warning will show. Select `Allow` to confirm.
3. **Trust the certificate**. The proxy will install a certificate called `Titanium Root Certificate Authority`. Open `Keychain Access`. Enter `Titanium Root Certificate Authority` in the search box. Open the certificate shown by double clicking it. Expand the `Trust` section. Change the `When using this certificate:` dropdown to `Always Trust`. Close the certificate window and confirm changes. Enter your admin name and password to confirm your settings.
4. **Configure your network adaptor**. Open `Network` settings. Select the adaptor to configure and select the `Advanced...` button. Go to the `Proxies` tab. Check `Secure Web Proxy (HTTPS)` in the list of configurable proxies. Enter `0.0.0.0`:`8000` in the `Secure Web Proxy Server` field. Select `OK` and then `Apply` to confirm the changes.

The terminal will display the following output:

```cmd
WARNING: File responses.json not found in the current directory. No mocks will be provided
Listening on 0.0.0.0:8000...
  WARNING: Configure your operating system to use this proxy's port and address
Press CTRL+C to stop the Microsoft Graph Developer Proxy
```

Every time you use the proxy, you will need to ensure that you have enabled the proxy in Network to intercept traffic. When you stop the proxy using <kbd>CTRL</kbd> + <kbd>C</kdb> you will need to disable the proxy in Network.

</details>

The proxy is running with the following defaults.

- There will be a 50% chance of a request being failed with a random [supported HTTP error status codes](./Supported-HTTP-error-status-codes).
- All requests sent to Microsoft Graph and SharePoint Online APIs will be intercepted.
- No requests will be mocked.

## Stop the proxy process safely

When you no longer require the proxy to be running you should always end the proxy process safely.

To safely end the proxy process:

1. Switch to the terminal window where the proxy process is running
2. Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to stop the process

> ⚠️ If you shutdown the terminal session, the proxy will not be unregistered correctly which may lead to you experiencing some [common problems](./How-to-guides#common-problems).

> ℹ️ If you are using macOS, you should also uncheck the `Secure Web Proxy (HTTPS)` proxy configured on your network adaptor when you no longer need to use the proxy.

## Test from command line

To test that the proxy is setup correctly, let's stop and start the proxy again.

This time let's provide some options to configure the proxy so that all requests fail with a 429 response and disable mocks.

```sh
msgraph-developer-proxy --no-mocks --allowed-errors 429 --failure-rate 100
```

From the command line issue a request to the Microsoft Graph.

<details>
  <summary>PowerShell</summary>

```pwsh
Invoke-RestMethod -Uri "https://graph.microsoft.com/v1.0/me" -Proxy "http://0.0.0.0:8000"
```
</details>

<details>
  <summary>curl</summary>

```sh
curl -ikx http://0.0.0.0:8000 https://graph.microsoft.com/v1.0/me
```
</details>

The request is intercepted by the proxy and a 429 response is issued.

The proxy shows the below output.

```
[ REQUEST ]    GET https://graph.microsoft.com/v1.0/me
[  CHAOS  ]  ┌ 429 TooManyRequests
             └ GET https://graph.microsoft.com/v1.0/me
[ WARNING ]  ┌ To improve performance of your application, use the $select parameter.
             │ More info at https://aka.ms/graph/proxy/guidance/select
             └ GET https://graph.microsoft.com/v1.0/me
[   TIP   ]  ┌ To handle API errors more easily, use the Graph SDK.
             │ More info at https://aka.ms/graph/proxy/guidance/move-to-js-sdk
             └ GET https://graph.microsoft.com/v1.0/me
```

We can see that the proxy has logged that an incoming request to the Microsoft Graph has been intercepted. A chaos response has been issued from the proxy with the HTTP error status code `429 TooManyRequests`. A warning has been logged as the request did not use the OData `$select` parameter, with guidance on why it should be used. A tip has been logged as the request was not issued using Microsoft Graph SDK, with guidance on why it should be used.

## Intercept requests from any API

The proxy can be used to issue error responses against any API. To configure it to do so, change the contents of the `appsettings.json` file. The `appsettings.json` file is located in the `msgraph-developer-proxy` folder.

Open the file in a text editor and locate the `urlsToWatch` array in the root object (not in the plugins array). Add a new entry containing the URL of the API you want to use the proxy with. For example, if you wanted to intercept requests made to the Open AI API, you would add `"https://api.openai.com/v1/*"`.

## On to the next step

Now you’re ready to go on to the [next step](https://github.com/microsoftgraph/msgraph-developer-proxy/wiki/Start-the-proxy-for-the-first-time/Test-a-sample-app-with-Microsoft-Graph-Developer-Proxy) to test a sample web application that uses Microsoft Graph API using the proxy.

However, if you want to learn more about how to simulate errors and mock responses, take a look at our [How-to guides](./How-to-guides).
