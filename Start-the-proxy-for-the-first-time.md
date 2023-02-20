Depending on your operating system you will have different first run behaviours.

Expand the section relevant to your operating system.

<details>
  <summary>Windows 11</summary>

1. **Start the proxy**. Open a command prompt (or PowerShell session). Enter `msgraph-developer-proxy` and press <kbd>Enter</kbd>.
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
</details>
