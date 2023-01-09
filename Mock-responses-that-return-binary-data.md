For some requests you might want to respond with binary data like documents or images. 

In Graph Developer Proxy, you can define a binary response by setting the `responseBody` to a string value that starts with `@` followed by file path relative to the current working directory, for example:

```json
{
  "responses": [
    {
      "url": "https://graph.microsoft.com/v1.0/users/*/photo/$value",
      "method":  "GET",
      "responseBody": "@picture.jpg",
      "responseHeaders": {
        "content-type": "image/jpeg"
      }
    }
  ]
}
```

When you call `GET https://graph.microsoft.com/v1.0/users/ben@contoso.com/photo/$value`, you'll get the image stored in the `picture.jpg` file in the current directory.