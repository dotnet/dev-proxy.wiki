By default, the proxy console output uses [text labels](./Console-output-text-labels.md).

If you prefer icons instead of labels, you can change the output to use either [ASCII](./Console-output-ASCII-icons.md), or NerdFont icons by using the `--labelMode` option.

To make the change, update the `labelMode` property value in the [appsettings.json](./App-settings.md) file stored in your installation directory.

## ASCII icons

To use ASCII icons, use:

```json
"labelMode": "text",
```

## Nerdfont icons

To change to NerdFont icons, ensure that you have a compatible variable-width [font installed](https://www.nerdfonts.com/font-downloads), use:

```json
"labelMode": "nerdFont",
```
