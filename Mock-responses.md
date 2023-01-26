To define mock responses, create a file named `responses.json` in the current working directory.

This allows you to define a specific set of responses for each project that you work with.

Following is a sample `responses.json` file:

```json
{
  "responses": [
    {
      "url": "https://graph.microsoft.com/v1.0/me",
      "method":  "GET",
      "responseBody": {
        "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#users/$entity",
        "businessPhones": [
          "+1 412 555 0109"
        ],
        "displayName": "Megan Bowen",
        "givenName": "Megan",
        "jobTitle": "Auditor",
        "mail": "MeganB@M365x214355.onmicrosoft.com",
        "mobilePhone": null,
        "officeLocation": "12/1110",
        "preferredLanguage": "en-US",
        "surname": "Bowen",
        "userPrincipalName": "MeganB@M365x214355.onmicrosoft.com",
        "id": "48d31887-5fad-4d73-a9f5-3c356e68a038"
      },
      "responseHeaders": {
        "content-type": "application/json; odata.metadata=minimal"
      }
    },
    {
      "url": "https://graph.microsoft.com/v1.0/me/photo",
      "method":  "GET",
      "responseCode": 404
    }
  ]
}
```

The file defines an `responses` property with an array of [responses](https://github.com/microsoftgraph/msgraph-developer-proxy/wiki/Responses-object).

Mocks are matched in the order in which they are defined in the `responses.json` file, first matching response taking precedence over others. If you'd define multiple responses with the same URL and method, the first matching response would be used.

For a configuration file like:

```json
{
  "responses": [
    {
      "url": "https://graph.microsoft.com/v1.0/me/photo",
      "method":  "GET",
      "responseCode": 500
    },
    {
      "url": "https://graph.microsoft.com/v1.0/me/photo",
      "method":  "GET",
      "responseCode": 404
    }
  ]
}
```

All `GET` requests to `https://graph.microsoft.com/v1.0/me/photo` would respond with `500 Internal Server Error`.

A sample file, [responses.sample.json](https://github.com/microsoftgraph/msgraph-developer-proxy/blob/main/msgraph-developer-proxy/responses.sample.json) is provided in the download ZIP.
