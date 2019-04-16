I first researched online methods on ways to implement a language translator application. I found the easiest way would be to use an API. In this case, I chose Yandex's Translate API.

## Yandex's Translate API
The API provides access to the Yandex online machine translation service. It supports more than 90 languages and can translate separate words or complete texts. There are three main interfaces that you can use for accessing the Yandex.Translate API over HTTPS:
* XML interface (returns the response as an XML document).
* [JSON](http://www.json.org/) interface (returns the response as JavaScript objects with the same names and semantics as the XML elements).
* JSONP interface (returns the response as JavaScript objects wrapped in a callback function with the specified name).

All the interfaces have the same functionality and use the same set of input parameters.

There are three main steps to this API; getting the list of supported languages, detecting the source language, and translating the text:

### Getting the list of supported languages
#### JSON and JSONP interfaces
The response is returned in JSON format. If the `callback `parameter is set, the JSON object is wrapped in a function with the name specified in this parameter (JSONP).

#### Request syntax
`
https://translate.yandex.net/api/v1.5/tr.json/getLangs
 ? key=<API key>
 & [ui=<language code>]
 & [callback=<name of the callback function>]
`
#### Query Parameters
`key = API key. It is issued free of charge.`

`ui = Required parameter. In the response, supported languages are listed in the langs field with the definitions of the language codes. Language names are output in the language corresponding to the code in this parameter. All the language codes are shown in the list of supported languages.`

`callback = The name of the callback function. Use for getting a JSONP response.`

#### XML interface
The response is returned in XML format.

#### Request syntax
`
https://translate.yandex.net/api/v1.5/tr/getLangs`
 `? key=<API key>`
 `& ui=<language code>
`

#### Query parameters
`key = API key. It is issued free of charge.`

`ui = Required parameter. In the response, supported languages are listed in the langs field with the definitions of the language codes. Language names are output in the language corresponding to the code in this parameter. All the language codes are shown in the list of supported languages.`

#### Response codes
Explanations of possible response codes. A response code is returned only if the request fails.

**Value** **Description**
<br>
401          Invalid API key
<br>
402          Blocked API key