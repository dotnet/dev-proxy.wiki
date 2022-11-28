This is the part of the tutorial with the greatest potential for stumbling-blocks, because it involves the installation of software. However the components are very reliable and the vast majority of users encounter no problems at all.

If you do run into any difficulties, please don’t hesitate to contact us by raising a [new issue](https://github.com/microsoftgraph/msgraph-developer-proxy/issues/new) and we will be glad to help you out.

### Download latest Microsoft Graph Developer Proxy release

The proxy is provided as an executable which you can download for your operating system from the [Releases](https://github.com/microsoftgraph/msgraph-developer-proxy/releases) page. 

Download the file most relevant to you and extract all the files contained in the ZIP file into a directory of your choice.

> For the rest of the tutorial we are going to assume that you have installed the proxy to your `home` directory in a folder called `msgraph-developer-proxy`. This is not mandatory for the proxy to work, you can store the proxy files in any location. This is simply for the sake of simplicity whilst you follow the tutorial.

### Add to PATH (optional)

This is an optional step, but to fully benefit of all features of Microsoft Graph Developer Proxy, we recommend that you add its location to the environment path for your operating system.

By doing so, you'll be able to start the proxy from any directory and will be able to use project-specific mock responses. 

Approaches are different for each supported operating system.

<details>
  <summary>Windows</summary>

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
  <summary>macOS</summary>

  1. Open your terminal profile in a text editor > `~/.bash_profile` or `~.zshrc` depending on your shell
  2. Update or add `PATH` environment variable to the file > `export PATH=".:$PATH:/opt/xyz/bin"`
  3. Reload your profile > `source ~/.bash_profile` or `source ~/.zshrc`
</details>

<details>
  <summary>Linux (Ubuntu)</summary>

  1. Open your terminal profile in a text editor > `~/.bashrc` or `~.zshrc` depending on your shell
  2. Update or add `PATH` environment variable to the file > `export PATH=/opt/xyz/bin:$PATH"`
  3. Reload your profile > `. .bashrc` or `. .zshrc`
</details>


