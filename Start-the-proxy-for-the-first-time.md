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

Every time you start the proxy it is registered as a system wide proxy and is de-registered when you stop the proxy using <kbd>Ctrl</kbd> + <kbd>C</kbd>.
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

- There will be a 50% chance of a request being failed with a random [supported HTTP error code](./Supported-HTTP-error-codes).
- Any requests sent to Microsoft Graph and SharePoint Online APIs will be intercepted.
- No requests will be mocked as `responses.json` cannot be found.

Stop the proxy by using <kbd>Ctrl</kbd> + <kbd>C</kbd>.

To test that the proxy is setup correctly, let's start the proxy again. This time let's configure it so that all requests fail with a 429 and disable mocks. We will issue a request to the Microsoft Graph as a test.

```sh
msgraph-developer-proxy --no-mocks --allowed-errors 429 --failure-rate 100
```

Send an HTTP request from the command line.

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

The request will be intercepted by the proxy. A 429 response is issued and the below output is generated.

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

We can see that the proxy has logged that an incoming request to the Microsoft Graph has been intercepted. A chaos response has been issued with the HTTP code `429 TooManyRequests` to fail the request.

The proxy can be used against any API, so if you want to s