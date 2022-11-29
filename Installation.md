This is the part of the tutorial with the greatest potential for stumbling-blocks, because it involves the installation of software. However the components are very reliable and the vast majority of users encounter no problems at all.

If you do run into any difficulties, please don’t hesitate to contact us by raising a [new issue](https://github.com/microsoftgraph/msgraph-developer-proxy/issues/new) and we will be glad to help you out.

### ⬇️ Download latest Microsoft Graph Developer Proxy release

The proxy is provided as an executable which you can download for your operating system from the [Releases](https://github.com/microsoftgraph/msgraph-developer-proxy/releases) page.

Download the file most relevant to you and extract all the files contained in the ZIP file into a directory of your choice.

For the rest of the tutorial we are going to assume that you have extracted the proxy files into a folder called `msgraph-developer-proxy` in your `home`. This is not mandatory location for the proxy to work, you can store the proxy files in any location, this is simply for the sake of simplicity whilst you follow the tutorial.

### 🌍 Make Microsoft Graph Developer Proxy globally available

This is an optional step, but to fully benefit of all features of Microsoft Graph Developer Proxy, we recommend that you add its location to the environment path for your operating system. 

This will enable you to start the proxy from any directory and will be able to use project-specific mock responses.

Updating the path differs across operating systems, follow the steps below that are relevant to the operating system that you use.

<details>
  <summary>🪟 Windows</summary>

  1. On the `Start` menu, right-click `Computer`.
  2. On the context menu, click `Properties`.
  3. In the `System` dialog box, click `Advanced system settings`.
  4. On the `Advanced` tab of the `System Properties` dialog box, click `Environment Variables`.
  5. In the `System Variables` box of the `Environment Variables` dialog box, scroll to `Path` and select it.
  6. Click the lower of the two `Edit` buttons in the dialog box.
  7. In the `Edit System Variable` dialog box, scroll to the end of the string in the `Variable value` box and add a semicolon (`;`).
  8. Add the new path after the semicolon.
  9. Click `OK` in three successive dialog boxes, and then close the `System dialog` box.
</details>

<details>
  <summary>💻 macOS</summary>

  1. Open your shell profile* in a text editor > `~/.zshrc`
  2. Update `PATH` environment variable with location of the proxy > `export PATH=".:$PATH:$HOME/msgraph-developer-proxy"`
  3. Reload your profile > `source ~/.zshrc`

> *The example shows how to add the Microsoft Graph Developer Proxy to the PATH when using [zsh](https://www.zsh.org/) shell, depending the the shell you have the profile will differ.
</details>

### 💻 Additional configuration for macOS

If you plan to use the proxy on macOS, there are some additional configuration steps that are required for you to carry out.

<details>
  <summary>⚡️ Make the Microsoft Graph Proxy binary an executable</summary>

1. Open a terminal prompt
2. Execute `chmod +x ~/msgraph-developer-proxy/msgraph-developer-proxy`
</details>

<details>
  <summary>🔐 Trust the application</summary>
macOS includes a technology called Gatekeeper, that's designed to ensure that only trusted software runs on your Mac, as the current release of Microsoft Graph Developer Proxy is not signed, you need to provide confirmation that you trust the application.

1. Open a terminal prompt
2. Execute `msgraph-developer-proxy`. A warning prompt will be displayed with the message, `"msgraph-developer-proxy" cannot be opened because the developer cannot be verified`. Select `Cancel` to close the prompt.
3. Open the `General` tab in the `Security & Privacy` settings. Select `Allow anyway` to trust the app.
4. Open a terminal prompt
5. Execute `msgraph-developer-proxy`. A warning prompt will be displayed with the message, `macOS cannot verify the developer of "msgraph-developer-proxy". Are you sure you want to open it?`. Select `Open` to confirm.
6. A warning prompt will be displayed with the message, `Do you want the application "msgraph-developer-proxy" to accept incoming network connections?`. Select `Allow` to confirm.
7. The Microsoft Graph Developer proxy will start and messaged sent to the terminal window. Press `Enter` to safely end the proxy.
</details>

<details>
  <summary>🔐 Trust the certificate used to decrypt HTTPS traffic</summary>

1. Open `Keychain Access`
2. Enter `Titanium Root Certificate Authority` in the search box
3. Open the certificate by double clicking it
4. Expand the `Trust` section
5. Change the `When using this certificate:` dropdown to `Always Trust`
6. Close the certificate window and confirm changes
</details>

<details>
  <summary>📡 Configure your network adaptor to use the the Microsoft Graph Developer Proxy</summary>

1. Open `Network` settings
2. Select the adaptor to configure and select the `Advanced...` button
3. Go to the `Proxies` tab
4. Check `Secure Web Proxy (HTTPS)` in the list of configurable proxies
5. Enter `0.0.0.0`:`8000` in the `Secure Web Proxy Server` field.
6. Select `OK` and then `Apply` to confirm the changes

> When you're finished using the proxy, uncheck the `Secure Web Proxy (HTTPS)` in the `Proxies` tab. Next time you want to use the proxy, you only need to enable this setting again.
</details>

### ⏭ On to the next step

Now you’re ready to go on to the [next step](./Using-the-Microsoft-Graph-Developer-Proxy-for-the-first-time).
