This is the part of the tutorial with the greatest potential for stumbling-blocks, because it involves the installation of software. However the components are very reliable and the vast majority of users encounter no problems at all.

If you do run into any difficulties, please don’t hesitate to contact us by raising a [new issue](https://github.com/microsoftgraph/msgraph-developer-proxy/issues/new) and we will be glad to help you out.

## Download latest release

1. [Download](https://github.com/microsoftgraph/msgraph-developer-proxy/releases/latest) the ZIP file for your operating system.
2. Extract the contents of the ZIP into a folder.

> ℹ️ We recommend extracting the files to a folder called `msgraph-developer-proxy` in your `home` directory. The tutorial steps assume that you have saved the files to this location, but you can store them anywhere.

## Make the proxy globally available

This enables starting the proxy from any directory and project specific mock responses.

Updating the path differs across operating systems. Follow the steps below that are relevant to the operating system that you use.

<details>
  <summary>Windows 11</summary>

  1. Open the `Start` menu.
  1. Enter `Edit environment variables for your account` into the search box, select the result in the list to open the `Environment Variables` dialog box.
  1. In the `User variables for <username>` section, select the row with the variable name of `Path` and select the `Edit...` button.
  1. In the `Edit environment variable` dialog box, select the `New` button.
  1. Enter `%USERPROFILE%\msgraph-developer-proxy` into the new row and select `OK`.
  1. Select `OK` to confirm changes.
</details>

<details>
  <summary>macOS Monterey</summary>

<<<<<<< HEAD
The below steps show how to add the proxy to PATH when using [zsh](https://www.zsh.org/) shell. Depending on the shell you use, your profile file may differ.
=======
  1. Open your shell profile* in a text editor > `~/.zshrc`.
  2. Update `PATH` environment variable with location of the proxy > `export PATH=".:$PATH:$HOME/msgraph-developer-proxy"`.
  3. Reload your profile > `source ~/.zshrc`.

> *The example shows how to add the Microsoft Graph Developer Proxy to PATH when using [zsh](https://www.zsh.org/) shell, depending on the shell you have, your profile file may differ.
</details>

## Extra configuration for macOS

If you are using macOS, there are extra configuration steps required for you to carry out.

<details>
  <summary>1. Trust the application</summary>
macOS includes a technology called [Gatekeeper](https://support.apple.com/en-gb/guide/security/sec5599b66df/web). This ensures that only trusted software runs on your machine.

As the current release of proxy is not signed, you will need to trust the application.

1. Open a terminal prompt
2. Execute `mgdp`. A warning prompt will be displayed with the message, `"mgdp" cannot be opened because the developer cannot be verified`. Select `Cancel` to close the prompt.
3. Open the `General` tab in the `Security & Privacy` settings. Select `Allow anyway` to trust the app.
4. Open a terminal prompt
5. Execute `mgdp`. A warning prompt will be displayed with the message, `macOS cannot verify the developer of "mgdp". Are you sure you want to open it?`. Select `Open` to confirm.
6. A warning prompt will be displayed with the message, `Do you want the application "mgdp" to accept incoming network connections?`. Select `Allow` to confirm.
7. The Microsoft Graph Developer proxy will start and messaged sent to the terminal window. Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to safely end the proxy.
</details>

<details>
  <summary>2. Trust the certificate used to decrypt HTTPS traffic</summary>

1. Open `Keychain Access`
2. Enter `Titanium Root Certificate Authority` in the search box
3. Open the certificate by double clicking it
4. Expand the `Trust` section
5. Change the `When using this certificate:` dropdown to `Always Trust`
6. Close the certificate window and confirm changes
</details>

<details>
  <summary>3. Configure your network adaptor to use the Microsoft Graph Developer Proxy</summary>

You can configure your network adaptor in two ways.

- Set the proxy manually in `Network` settings, or
- Set the proxy using the `networksetup` command-line utility

### Set the proxy using the `networksetup` command-line utility

1. Open a terminal prompt
2. Use `networksetup -listallnetworkservices`, to list the devices on your machine.
3. Use `networksetup -setsecurewebproxy <networkservice> <domain> <port>` (ex: `networksetup -setsecurewebproxy Wi-Fi 0.0.0.0 8000`) to set and enable the proxy on the specified device.

> To disable the proxy after use, use `networksetup -setsecurewebproxystate <networkservice> off` (ex: `networksetup -setsecurewebproxystate Wi-Fi off`).

> To enable the proxy for next use, use `networksetup -setsecurewebproxystate <networkservice> on` (ex: `networksetup -setsecurewebproxystate Wi-Fi on`)

### Set the proxy manually in Network settings

1. Open `Network` settings
2. Select the adaptor to configure and select the `Advanced...` button
3. Go to the `Proxies` tab
4. Check `Secure Web Proxy (HTTPS)` in the list of configurable proxies
5. Enter `0.0.0.0`:`8000` in the `Secure Web Proxy Server` field.
6. Select `OK` and then `Apply` to confirm the changes

> ℹ️ When you're finished using the proxy, uncheck the `Secure Web Proxy (HTTPS)` in the `Proxies` tab. Next time you want to use the proxy, you only need to enable this setting again.
>>>>>>> 27d1a61 (Update executable name to mgdp)

  1. Open your shell profile in a text editor > `~/.zshrc`.
  1. Update `PATH` environment variable with location of the proxy > `export PATH=".:$PATH:$HOME/msgraph-developer-proxy"`.
  1. Reload your profile > `source ~/.zshrc`.
</details>

## On to the next step

Now you’re ready to go on to the [next step](./Using-the-proxy-for-the-first-time).
