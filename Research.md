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

##### Request syntax
`
https://translate.yandex.net/api/v1.5/tr.json/getLangs
 ? key=<API key>
 & [ui=<language code>]
 & [callback=<name of the callback function>]
`
##### Query Parameters
`key = API key. It is issued free of charge.`

`ui = Required parameter. In the response, supported languages are listed in the langs field with the definitions of the language codes. Language names are output in the language corresponding to the code in this parameter. All the language codes are shown in the list of supported languages.`

`callback = The name of the callback function. Use for getting a JSONP response.`

#### XML interface
The response is returned in XML format.

##### Request syntax
`
https://translate.yandex.net/api/v1.5/tr/getLangs`
 `? key=<API key>`
 `& ui=<language code>
`

##### Query parameters
`key = API key. It is issued free of charge.`

`ui = Required parameter. In the response, supported languages are listed in the langs field with the definitions of the language codes. Language names are output in the language corresponding to the code in this parameter. All the language codes are shown in the list of supported languages.`

##### Response codes
Explanations of possible response codes. A response code is returned only if the request fails.

**Value** **Description**
<br>
401          Invalid API key
<br>
402          Blocked API key

***

## RestSharp
There are several ways to create a web service or web request in .NET. I decided to go with RestSharp as it has a number of features and benefits such as:

#### Benefits
* One of the best libraries to use if you frequently use REST to consume HTTP APIs in DotNet.
* Asynchronous request handling is one of the foremost requirements for programming on Windows platforms. RestSharp supports both synchronous and asynchronous requests, making it a perfect fit for Windows applications.
* Saves on programming time and equips developers with useful tools that aid in creating elegant applications that are easy to debug.

#### Features
* Both synchronous and asynchronous requests
* Automatic XML and JSON parsing, including fuzzy element name matching (“product_id” in XML/JSON will match C# property named ‘ProductId’)
* Multipart file/form uploads
* Support for features such as GET, PUT, HEAD, POST, DELETE and OPTIONS

RestSharp works best as the foundation for a proxy class for an API, which is the way it is being used in this application. The most basic features of RestSharp include creating a request, adding parameters to the request, execution, and handling of said request, deserialization, and authentication. Examples of this can be seen in the functions: `LoadLanguages`, `EntText_TextChanged`, and `BtnTranslate_Clicked`.

#### How it works within the application
In this application, a request is handeled in two simple steps. RestSharp aids in this:
* RestSharp first gets a `serverResponse` by calling the 'Request' function on the `detectSourceLanguage` function, and taking in the API Key and entered text.
* This response is then deserialized using the Newtonsoft library.

These steps are more or less performed in the same way in all three functions that utilise RestSharp, with slight differences.

## Plugin.FilePicker
While you can easily read in a file using StreamReader in C#, this method didn't provide the functionality I desired. I decided to use the FilePicker plugin as it allowed the user to read in a file from **anywhere** on their PC. Using this plugin is pretty simple: 
* First, you make a `FileData` object. `CrossFilePicker.Current.PickFile()` is assigned to this. This opens File Explorer and allows the user to open their desired file.
* If the file isn't null, the name of the file is displayed on screeen. The contents of the file are also stored in a DataArray. This DataArray, of which the bytes have decoded into a string, are read into the entry box, allowing the user to essentially translate the file.

## Speech-To-Text
As an extra feature, I wanted to have a way for the user to be able to translate text using speech-to-text functionality. Currently, this feature only works on the Android feature of the application. The functionality is implemented using the plugin `CurrentActivity` in conjunction with Android's native speech library. Please refer to the comments and code in the following interface and classes to see how the STT functionality is implemented: IVoiceRecognition, SpeechToTextImplementation, MainActivity, MainApplication.