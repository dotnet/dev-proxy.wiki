### Install Graph Developer Proxy

To install the proxy is easy

- Download the latest version of the ZIP file for your operating system from the [Releases](https://github.com/microsoftgraph/msgraph-developer-proxy/releases) page
- Extract the archive to a folder of your choice

Graph Developer Proxy doesn't need an installation and you can run it from any location on your machine.

> **Tip**
>
> To fully benefit of all features of Graph Developer Proxy, add its location to the environment path. That way, you'll be able to start it from any directory and will be able to use project-specific mocks.

### First-time use

#### Windows

When started, Graph Developer Proxy automatically registers itself as a system-wide proxy on your machine.

When you start Graph Developer Proxy for the first time, you'll be prompted to install a local certificate. This certificate is necessary to decrypt requests to the Microsoft Graph API.

After installing the certificate, you'll be also prompted to allow Graph Developer Proxy to communicate on your private and public network.

#### macOS

- make the Graph Developer Proxy binary executable:
  - open terminal and change the working directory to the location of Graph Developer Proxy
  - run `chmod +x ./msgraph-developer-proxy`
  - open the location of Graph Developer Proxy in Finder
  - on the keyboard press **Option** and open the context menu of the **msgraph-developer-proxy** executable. From the context menu, choose **Open**, in the dialog choose **Open**
- trust the certificate to decrypt SSL traffic:
  - Open **KeyChain Access**
  - in the search box, search for **Titanium Root Certificate Authority**
  - open the certificate and in the **Trust** section, set **Always Trust**
  - close the certificate window and confirm changes
- set Graph Developer Proxy as your system proxy:
  - in **Network preferences**, select your adapter and click the **Advanced...** button
  - open **Proxies**
  - select **Secure Web Proxy (HTTPS)**
  - in the **Secure Web Proxy Server** enter `0.0.0.0` and the port you're running the proxy on (`8000` by default)
  - click **OK** and then **Apply** to save the changes

When you're finished using the proxy, in the **Network preferences**, disable the **Secure Web Proxy (HTTPS)**. Next time you want to use the proxy, you'll only need to enable this setting again.

#### Linux

### Use the proxy

After starting the proxy, it will listen to all requests on your machine. When it detects a request to the Microsoft Graph API, it will intercept it. It will pass all other request through to their destination servers.

If you've defined a mock response to the specific request, the proxy will serve the configured response. If there's no matching mock response, or you've temporarily disabled mock responses, the proxy will continue processing the request.

Depending on the configured fail ratio, the proxy will either pass the request through to Microsoft Graph or return one of the relevant network codes with a matching error response.

> **Important**
>
> When closing the proxy, press the Enter key in the proxy's window, so that the proxy unregisters itself from your machine. If you terminate the proxy's process, you will lose network connection. To restore your connection in such case, start the proxy again, and close it by pressing Enter.

### Uninstall Graph Developer Proxy

Remove the folder with proxy from your disk. Graph Developer Proxy doesn't create any additional files or registry entries (Windows) on your machine. Remove the certificate installed by Graph Developer Proxy.

On macOS remove the **~/.config/rootCert.pfx** file.