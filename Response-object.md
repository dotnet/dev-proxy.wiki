Each response has the following properties:

Property|Description|Required|Default value|Sample value
--|--|:--:|--|--
`url`|Server-relative URL to a Microsoft Graph API to respond to|yes||`/v1.0/me`
`method`|Http verb used to match request in conjunction with `url`|yes||`GET`
`responseBody`|Body to send as the response to the request|no|_empty_|See above
`responseCode`|Response status code|no|`200`|`404`
`responseHeaders`|Collection of headers to include in the response|no|_empty_|See above