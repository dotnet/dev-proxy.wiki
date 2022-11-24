Graph Developer Proxy offers you the ability to define mock responses to specific Graph API calls. This capability is invaluable if you want to test your application with specific test cases or want to demonstrate your application with a set of data that is often time-sensitive and inconvenient to manage on an actual Microsoft 365 tenant.

## Mock responses structure

To define mock responses, create a file named `responses.json` in the current working directory. This allows you to define a specific set of responses for each project that you work with.

Following is a sample `responses.json` file:

```json
{
  "responses": [
    {
      "url": "/v1.0/me",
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
      "url": "/v1.0/me/photo",
      "method":  "GET",
      "responseCode": 404
    }
  ]
}
```

The file defines an `responses` property with an array of responses. Each response has the following properties:

Property|Description|Required|Default value|Sample value
--|--|:--:|--|--
`url`|Server-relative URL to a Microsoft Graph API to respond to|yes||`/v1.0/me`
`method`|Http verb used to match request in conjuction with `url`|yes||`GET`
`responseBody`|Body to send as the response to the request|no|_empty_|See above
`responseCode`|Response status code|no|`200`|`404`
`responseHeaders`|Collection of headers to include in the response|no|_empty_|See above

## Mock responses order

Mocks are matched in the order in which they are defined in the `responses.json` file, first matching response taking precedence over others. If you'd define multiple responses with the same URL and method, the first matching response would be used.

For a configuration file like:

```json
{
  "responses": [
    {
      "url": "/v1.0/me/photo",
      "method":  "GET",
      "responseCode": 500
    },
    {
      "url": "/v1.0/me/photo",
      "method":  "GET",
      "responseCode": 404
    }
  ]
}
```

all `GET` requests to `/v1.0/me/photo` would respond with `500 Internal Server Error`.

> **Important**
>
> The order of mock responses is especially important when working with wildcard URLs.

## Mock responses to multiple URLs with wildcards

When defining mock responses, you can define a specific URL to mock, but also a URL pattern by replacing part of the URL with an `*` (asterisk), for example:

```json
{
  "responses": [
    {
      "url": "/v1.0/users/*",
      "method":  "GET",
      "responseBody": {
        "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#users/$entity",
        "businessPhones": [
          "+1 425 555 0109"
        ],
        "displayName": "Adele Vance",
        "givenName": "Adele",
        "jobTitle": "Product Marketing Manager",
        "mail": "AdeleV@M365x214355.onmicrosoft.com",
        "mobilePhone": null,
        "officeLocation": "18/2111",
        "preferredLanguage": "en-US",
        "surname": "Vance",
        "userPrincipalName": "AdeleV@M365x214355.onmicrosoft.com",
        "id": "87d349ed-44d7-43e1-9a83-5f2406dee5bd"
      }
    }
  ]
}
```

would respond to`GET` requests for `/v1.0/users/bob@contoso.com` and `/v1.0/users/steve@contoso.com` with the same mock response.

If a URL of a mock response contains an `*`, it's used as a regular expression, where each `*` is converted into a `.*`, basically matching any sequence of characters. This is important to keep in mind, because if a pattern is too broad and defined before more specific mocks, it could unintetionally return unexpected responses, for example:

```json
{
  "responses": [
    {
      "url": "/v1.0/users/*",
      "method":  "GET",
      "responseBody": {
        "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#users/$entity",
        "businessPhones": [
          "+1 425 555 0109"
        ],
        "displayName": "Adele Vance",
        "givenName": "Adele",
        "jobTitle": "Product Marketing Manager",
        "mail": "AdeleV@M365x214355.onmicrosoft.com",
        "mobilePhone": null,
        "officeLocation": "18/2111",
        "preferredLanguage": "en-US",
        "surname": "Vance",
        "userPrincipalName": "AdeleV@M365x214355.onmicrosoft.com",
        "id": "87d349ed-44d7-43e1-9a83-5f2406dee5bd"
      }
    },
    {
      "url": "/v1.0/users/48d31887-5fad-4d73-a9f5-3c356e68a038",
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
      }
    }
  ]
}
```

for request `GET /v1.0/users/48d31887-5fad-4d73-a9f5-3c356e68a038`, the proxy would return `Adele Vance` instead of `Megan Bowen`, because the asterisk at the end matches any series of characters. The correct way to define these responses, would be to change their order in the array:

```json
{
  "responses": [
    {
      "url": "/v1.0/users/48d31887-5fad-4d73-a9f5-3c356e68a038",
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
      }
    },
        {
      "url": "/v1.0/users/*",
      "method":  "GET",
      "responseBody": {
        "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#users/$entity",
        "businessPhones": [
          "+1 425 555 0109"
        ],
        "displayName": "Adele Vance",
        "givenName": "Adele",
        "jobTitle": "Product Marketing Manager",
        "mail": "AdeleV@M365x214355.onmicrosoft.com",
        "mobilePhone": null,
        "officeLocation": "18/2111",
        "preferredLanguage": "en-US",
        "surname": "Vance",
        "userPrincipalName": "AdeleV@M365x214355.onmicrosoft.com",
        "id": "87d349ed-44d7-43e1-9a83-5f2406dee5bd"
      }
    }
  ]
}
```

> **Tip**
>
> As a rule of thumb, define the mocks with the longest (most specific) URLs first. Put mocks with shorter URLs and URLs with wildcards (less specific) towards the end of the array.

## Respond to requests with binary data

For some requests you might want to respond with binary data like documents or images. In Graph Developer Proxy, you can define a binary response by setting the `responseBody` to a string value that starts with `@` followed by file path relative to the current working directory, for example:

```json
{
  "responses": [
    {
      "url": "/v1.0/users/*/photo/$value",
      "method":  "GET",
      "responseBody": "@picture.jpg",
      "responseHeaders": {
        "content-type": "image/jpeg"
      }
    }
  ]
}
```

When you call `GET /v1.0/users/ben@contoso.com/photo/$value`, you'll get the image stored in the `picture.jpg` file in the current directory.