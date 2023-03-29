By default, all requests that are made from your machine to the URLs  configured in [appsettings.json](./App-settings) file are monitored.

However, you might also want to isolate and only monitor requests being made from specific processes such as a terminal window or web browser.

To monitor processes by their given process ids, use the `--watch-pids` option:

```cmd
mgdp –watch-pids 870,135100
```

To monitor processes by their given process names, use the `--watch-process-names` option:

```cmd
mgdp –watch-process-names msedge,pwsh
```
