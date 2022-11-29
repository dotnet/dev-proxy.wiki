> This is a step-by-step introduction intended for beginners.

In this tutorial you will learn how to use the Microsoft Graph Developer Proxy for the first time against a sample application.

> Have you installed and configured the proxy on your local machine? If not, [do that now](./Installation).

### ⏸ Before you begin

The sample you will use has been designed with keeping dependencies to an absolute minimum, however there are a few things that you will need.

You will need a Microsoft 365 Tenant and be able to use an account that has permissions to create an Azure AD App Registrations in your tenant.

We highly recommend that you use a Microsoft 365 Developer Tenant with content packs installed when using this sample. You can create a developer tenant by [signing up to the Microsoft 365 Developer Program](https://aka.ms/m365/).

### ⚙️ Clone the sample app

Clone this repository to your local machine and follow the instructions in [samples/readme.md](https://github.com/microsoftgraph/msgraph-developer-proxy/blob/main/samples/readme.md) to configure the sample app.

```sh
git clone https://github.com/microsoftgraph/msgraph-developer-proxy.git
```

### 🏁 Start the proxy for the first time

Open up a terminal session and change to the `samples` directory.

> If you are using macOS, have you completed the additional configuration steps for macOS? If not, [do that now](./Installation#-additional-configuration-for-macos) and ensure that you have enabled the `Secure Web Proxy (HTTPS)` protocol on your network adaptor.

To start the proxy, enter `msgraph-developer-proxy` and press `Enter`.

> If you are using Windows, you will be prompted twice the first time you run the proxy.
> 
> A Security Warning prompt stating that you are about to install a certificate, `Titanium Root Certificate Authority` which will be used by the proxy to decrypt HTTPS traffic from your application. Select `Yes` to confirm that you want to install the certificate.
> A Windows Security Alert prompt stating that Windows Defender Firewall has blocked the proxy. To allow traffic through the firewall, check the options appropriate to your preferences and then select the `Allow access` button to continue.

When the proxy has started, the terminal will display the following output.

```cmd
Configuring proxy for cloud global - graph.microsoft.com
Listening on 'ExplicitProxyEndPoint' endpoint at Ip 0.0.0.0 and port: 8000
Set endpoint at Ip 0.0.0.0 and port: 8000 as System HTTP Proxy
Set endpoint at Ip 0.0.0.0 and port: 8000 as System HTTPS Proxy
Press Enter to stop the Microsoft Graph Developer Proxy
```

### 🚀 Launch the sample app

Now that we have the proxy, let's start the sample app to test it.

Open up a terminal session and change to the `samples` directory.

Enter `npx lite-server` and press `Enter` to start the sample app web server.

A web browser will be automatically launched and the sample app will be displayed.

### Test the sample app

In the running sample app, select the `Without SDK` button.

> If you get an empty page after clicking the `Without SDK` button, check that you have [configured the Azure AD App Registration](https://github.com/microsoftgraph/msgraph-developer-proxy/tree/main/samples#configure-azure-ad-app-registration) and created the `.env` file containing the `Client ID` of your App Registration.

Next, select the `Login` button and complete the authentication flow.

At this point, the Microsoft Graph Developer Proxy will start to introduce faults into your application by intercepting requests made to Microsoft Graph and failing 50% of those requests with a randomly [supported HTTP error status codes](./Supported-HTTP-error-status-codes).

If you take a look at the terminal session where the proxy is running, you will find messages telling you which requests have been detected, and whether they have been passed through the proxy (successful), or responded to with an error code (failed).

Take a moment to refresh the sample app and view the different errors that are generated, as well as how the sample app handles (or not, in this case) the failures introduced by the proxy.

In addition to the request messages, the proxy is able to detect whether or not your application is using a Microsoft Graph SDK. If an SDK is not being used it provides some additional guidance to help you can migrate your application to use a Microsoft Graph SDK and take advantage of the benefits that they offer, which make it easier for you to handle API errors like throttling, send complex batch operations and handle binary responses.

### End the proxy process safely

When you no longer require the proxy to be running you should end the proxy process safely.

To safely end the proxy process:

1. Switch to the terminal window where the proxy process is running
2. Press `Enter` to stop the process

> If you are using macOS, you should also uncheck the `Secure Web Proxy (HTTPS)` proxy configured on your network adaptor.