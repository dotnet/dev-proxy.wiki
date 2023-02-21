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

## On to the next step

Now you’re ready to go on to the [next step](./Using-the-proxy-for-the-first-time.md).
