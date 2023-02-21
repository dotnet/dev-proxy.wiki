This is a step-by-step tutorial intended for beginners.

> ⚠️ It assumes that you have started the proxy on your machine before. If not, do that [now](./Start-the-proxy-for-the-first-time.md).

You will learn how to use the proxy against a sample JavaScript client-side web application that calls Microsoft Graph.

## Before you begin

You will need:

- Microsoft 365 tenant.
- Account with permissions to create Azure Active Directory app registrations.

We recommend that you use a Microsoft 365 Developer Tenant with content packs installed.

> ℹ️ Get your free tenant by [signing up to the Microsoft 365 Developer Program](https://aka.ms/m365/).

You will also need to have the following installed and configured on your machine:

- Git (see [GitHub’s set up Git guide](https://help.github.com/en/github/getting-started-with-github/set-up-git)).
- [nodejs LTS](https://nodejs.org).

## 1. Clone and configure the sample app

Clone the repository.

```sh
git clone https://github.com/microsoftgraph/msgraph-developer-proxy.git
```

Follow the instructions in [samples/readme.md](https://github.com/microsoftgraph/msgraph-developer-proxy/blob/main/samples/readme.md) to configure the app.

## 2. Start the proxy

Open a terminal prompt, enter `msgraph-developer-proxy` and press <kbd>Enter</kbd>.

> ℹ️ If you are using macOS, you will also need to enable the `Secure Web Proxy (HTTPS)` proxy on your network adaptor.

## 3. Launch the sample app

Open a new terminal prompt and change to the `samples` directory.

Enter `npx lite-server` and press <kbd>Enter</kbd> to start the sample app web server.

<img width="1920" alt="Screenshot of the sample app running in Microsoft Edge browser on Windows 11. The app shows a large Microsoft Graph globe icon with two buttons below it. A primary button with the text 'With SDK' on it and a secondary button with the text 'Without SDK'." src="https://user-images.githubusercontent.com/11563347/204579849-6659d1a3-c2d9-45b2-8f64-530634ddeff5.png">

## 4. Test the sample app

In the running app, select the `Without SDK` button.

> ⚠️ If you get an empty page after clicking the `Without SDK` button, check that you have [configured the Azure AD App Registration](https://github.com/microsoftgraph/msgraph-developer-proxy/tree/main/samples#configure-azure-ad-app-registration). The issue occurs when the `.env` file containing the `Client ID` of your app registration is missing.

Select the `Login` button and complete the login flow.

<img width="1925" alt="image" src="https://user-images.githubusercontent.com/11563347/204581193-65c2aa39-fec7-4d2a-b642-d7350b881904.png">

The proxy introduces faults into your application by intercepting requests to Microsoft Graph. It fails 50% of the requests with a random [supported HTTP error status code](./Supported-HTTP-error-status-codes).

View the proxy output and take a moment to refresh the sample app. See how the sample app handles (or not, in this case) the failures introduced by the proxy.

<img width="1920" alt="Screenshot of the sample app running in Microsoft Edge. User avatars show in the app. The Edge Developer Tools are open to the side with errors shown in the console log." src="https://user-images.githubusercontent.com/11563347/204582466-b7fac795-63cb-4758-bb26-80b2f94f4d28.png">

## 5. Stop the proxy

Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to stop the process.

> ℹ️ If you are using macOS, you will also need to disable the `Secure Web Proxy (HTTPS)` proxy on your network adaptor.

## On to the next step

Now you’re ready to go on to the next step.

Take a look at our [How-to guides](./How-to-guides) to learn more about how to configure the proxy

Or, try our [sample JavaScript client-side web application](./Test-a-JavaScript-client-side-web-application.md) with the proxy.