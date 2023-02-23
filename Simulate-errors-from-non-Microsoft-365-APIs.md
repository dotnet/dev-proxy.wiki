By default, the proxy simulates errors responses based on Microsoft Graph. 

Whilst you can use the built in chaos handler with any API, the responses will be from Microsoft Graph.

When using the proxy to test non Microsoft 365 APIs, you should provide your own error responses.

The below steps show how to configure error responses for the Open AI API as an example.

Open `appsettings.json` in the install folder.

Create a new object in the `plugins` array. This creates a new instance of the `GenericRandomErrorPlugin`, defines the specific URLs for the plugin to watch for and a reference to the plugin configuration.

```json
{
    "name": "GenericRandomErrorPlugin",
    "disabled": false,
    "pluginPath": "GraphProxyPlugins\\msgraph-developer-proxy-plugins.dll",
    "configSection": "openAIAPI",
    "urlsToWatch": [
        "https://api.openai.com/*"
     ]
   }
```

Create the plugin configuration object in the root. This provides the plugin with the failure rate and the location of the error responses.

```json
"openAIAPI": {
    "rate": 90,
    "errorsFile": "errors-openai.json"
}
```

Create the `errors-openai.json` file in the install folder. This file contains the possible error responses that can be returned when the plugin sends an error response.

```json
{
  "responses": [
    {
      "statusCode": 429,
      "headers": {
        "content-type": "application/json; charset=utf-8"
      },
      "body": {
        "error": {
          "message": "Rate limit reached for default-text-davinci-003 in organization org-K7hT684bLccDbBRnySOoK9f2 on tokens per min. Limit: 150000.000000 / min. Current: 160000.000000 / min. Contact support@openai.com if you continue to have issues. Please add a payment method to your account to increase your rate limit. Visit https://beta.openai.com/account/billing to add a payment method.",
          "type": "tokens",
          "param": null,
          "code": null
        }
      }
    },
    {
      "statusCode": 429,
      "headers": {
        "content-type": "application/json; charset=utf-8"
      },
      "body": {
        "error": {
          "message": "Rate limit reached for default-text-davinci-003 in organization org-K7hT684bLccDbBRnySOoK9f2 on requests per min. Limit: 60.000000 / min. Current: 70.000000 / min. Contact support@openai.com if you continue to have issues. Please add a payment method to your account to increase your rate limit. Visit https://beta.openai.com/account/billing to add a payment method.",
          "type": "requests",
          "param": null,
          "code": null
        }
      }
    },
    {
      "statusCode": 429,
      "addDynamicRetryAfter": true,
      "headers": {
        "content-type": "application/json; charset=utf-8"
      },
      "body": {
        "error": {
          "message": "The engine is currently overloaded, please try again later.",
          "type": "requests",
          "param": null,
          "code": null
        }
      }
    }
  ]
}
```

If your API URL has been added to the global `urlsToWatch` array, you should remove it to avoid plugin conflicts.

Restart the proxy for the changes to take effect.
