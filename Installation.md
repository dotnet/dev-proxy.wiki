This is the part of the tutorial with the greatest potential for stumbling-blocks, because it involves the installation of software. However the components are very reliable and the vast majority of users encounter no problems at all.

If you do run into any difficulties, please don’t hesitate to contact us by raising a [new issue](https://github.com/microsoftgraph/msgraph-developer-proxy/issues/new) and we will be glad to help you out.

## Download latest Microsoft Graph Developer Proxy release

The proxy is provided as an executable which you can download for your operating system from the [Releases](https://github.com/microsoftgraph/msgraph-developer-proxy/releases) page.

1. Download the package for your operating system.
2. Create a folder called `msgraph-developer-proxy` in your `home` directory.
3. Extract the contents of the package into the `msgraph-developer-proxy` folder.

> ℹ️ You can store the proxy files in any location, however we have done this for the sake of simplicity whilst you follow the tutorial. If you want to store the files in a different location, we recommend doing that _after_ you have completed the tutorial.

## Make Microsoft Graph Developer Proxy globally available

This is an optional step, but to fully benefit of all features of Microsoft Graph Developer Proxy, we recommend that you add its location to the environment path for your operating system. 

This will enable you to start the proxy from any directory and will be able to use project-specific mock responses.

Updating the path differs across operating systems, follow the steps below that are relevant to the operating system that you use.

<details>
  <summary>Windows 11</summary>

  1. Open the `Start` menu.
  2. Enter `Edit environment variables for your account` into the search box, select the result in the list to open the `Environment Variables` dialog box.
  3. In the `User variables for <username>` section, select the row with the variable name of `Path` and select the `Edit...` button.
  4. In the `Edit environment variable` dialog box, select the `New` button.
  5. Enter `%USERPROFILE%\msgraph-developer-proxy` into the new row and select `OK`.
  6. Select `OK` to confirm changes.
</details>

<details>
  <summary>macOS Monterey</summary>

  1. Open your shell profile* in a text editor > `~/.zshrc`.
  2. Update `PATH` environment variable with location of the proxy > `export PATH=".:$PATH:$HOME/msgraph-developer-proxy"`.
  3. Reload your profile > `source ~/.zshrc`.

> *The example shows how to add the Microsoft Graph Developer Proxy to PATH when using [zsh](https://www.zsh.org/) shell, depending on the shell you have, your profile file may differ.
</details>

## Additional configuration for macOS

If you plan to use the proxy on macOS, there are some additional configuration steps that are required for you to carry out.

<details>
  <summary>Trust the application</summary>
macOS includes a technology called Gatekeeper, that's designed to ensure that only trusted software runs on your Mac, as the current release of Microsoft Graph Developer Proxy is not signed, you need to provide confirmation that you trust the application.

1. Open a terminal prompt
2. Execute `msgraph-developer-proxy`. A warning prompt will be displayed with the message, `"msgraph-developer-proxy" cannot be opened because the developer cannot be verified`. Select `Cancel` to close the prompt.
3. Open the `General` tab in the `Security & Privacy` settings. Select `Allow anyway` to trust the app.
4. Open a terminal prompt
5. Execute `msgraph-developer-proxy`. A warning prompt will be displayed with the message, `macOS cannot verify the developer of "msgraph-developer-proxy". Are you sure you want to open it?`. Select `Open` to confirm.
6. A warning prompt will be displayed with the message, `Do you want the application "msgraph-developer-proxy" to accept incoming network connections?`. Select `Allow` to confirm.
7. The Microsoft Graph Developer proxy will start and messaged sent to the terminal window. Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to safely end the proxy.
</details>

<details>
  <summary>Trust the certificate used to decrypt HTTPS traffic</summary>

1. Open `Keychain Access`
2. Enter `Titanium Root Certificate Authority` in the search box
3. Open the certificate by double clicking it
4. Expand the `Trust` section
5. Change the `When using this certificate:` dropdown to `Always Trust`
6. Close the certificate window and confirm changes
</details>

<details>
  <summary>Configure your network adaptor to use the Microsoft Graph Developer Proxy</summary>

You can configure your network adaptor in two ways. 

- Set the proxy using the `networksetup` command-line utility, or 
- Set the proxy manually in `Network` settings

### Set the proxy using the `networksetup` command-line utility

1. Open a terminal prompt
2. Use `networksetup -listallnetworkservices`, to list the devices on your machine.
3. Use `networksetup -setsecurewebproxy <networkservice> <domain> <port>` (ex: `networksetup -setsecurewebproxy Wi-Fi 0.0.0.0 8000`) to set and enable the proxy on the specified device.

> To disable the proxy after use, use `networksetup -setsecurewebproxystate <networkservice> off` (ex: `networksetup -setsecurewebproxystate Wi-Fi off`).

> To enable the proxy for next use, use `networksetup -setsecurewebproxystate <networkservice> on` (ex: `networksetup -setsecurewebproxystate Wi-Fi on`)

### Set manually in Network settings

1. Open `Network` settings
2. Select the adaptor to configure and select the `Advanced...` button
3. Go to the `Proxies` tab
4. Check `Secure Web Proxy (HTTPS)` in the list of configurable proxies
5. Enter `0.0.0.0`:`8000` in the `Secure Web Proxy Server` field.
6. Select `OK` and then `Apply` to confirm the changes

> When you're finished using the proxy, uncheck the `Secure Web Proxy (HTTPS)` in the `Proxies` tab. Next time you want to use the proxy, you only need to enable this setting again.

</details>

## On to the next step

Now you’re ready to go on to the [next step](./Test-a-sample-app-with-Microsoft-Graph-Developer-Proxy).
