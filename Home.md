***
This page is still WIP
***

####API reference

| Ver<br>sion | Description | Parameters<br>and types | Returns |
| ------- | --------------- | -------------------- | ------- |
| 9 | Authenticate<br><sub> Sets the security token for this API session</sub> | <sub>aAuthString: String; // The API auth string</sub> | <sub>string // Returns an error or string of permissions</sub> |
| 21 | EnumToInt<TEnum><br><sub></sub> | <sub>aEnumValue: TEnum; // Enum value</sub> | <sub>Integer // Returns the value of an enum value as a Integer</sub> |
| 21 | EnumToString<TEnum><br><sub></sub> | <sub>aEnumValue: TEnum; // Enum value</sub> | <sub>string // Returns the name of an enum value as a string</sub> |
| 15 | FetchAuthEndpoint<br><sub> Retrieve the raw reply of a specific API version and function with parameters and authentication</sub> | <sub>aVersion: TAPIVersion; // The API version enum value <br> aFunction: TAPIFunction; // The API function enum value <br> aParams: array of TUrlParam; // An array of parameters, these can be IDs and Language codes <br> aAuthString: String; // Your API auth string</sub> | <sub>string // Returns the full reply in plain-text</sub> |
| 9 | FetchEndpoint<br><sub> Retrieve the raw reply of a specific API version and function with parameters</sub> | <sub>aVersion: TAPIVersion; // The API version enum value <br> aFunction: TAPIFunction; // The API function enum value <br> aParams: array of TUrlParam; // An array of parameters, these can be IDs and Language codes</sub> | <sub>string // Returns the full reply in plain-text</sub> |
| 9 | FetchRawEndpoint<br><sub> Retrieve the raw reply of a specific URL</sub> | <sub>aUrl: String; // The complete URL that you wish to call</sub> | <sub>string // Returns the full reply in plain-text</sub> |
| 9 | GetBuild<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>TGW2Version // Returns the GW2 build number</sub> |
| 12 | GetColorIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>TIntegerArray // Returns an array of color IDs</sub> |
| 12 | GetColors<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids and lang)</sub> | <sub>TGW2ColorArray // Returns an array of color objects</sub> |
| 10 | GetQuagganIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>array of string // Returns an array of Quaggan IDs</sub> |
| 23 | GetQuaggans<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids)</sub> | <sub>TGW2QuagganArray // Returns an array of Quaggan objects</sub> |
| 21 | GetTokenInfo<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aAuthStr: String; // The API auth string</sub> | <sub>TGW2Token // Returns an API security token</sub> |
| 25 | GetWorldIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>TIntegerArray // Returns an array of world IDs</sub> |
| 25 | GetWorlds<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids and lang)</sub> | <sub>TGW2WorldArray // Returns an array of world objects</sub> |
| 9 | SetTimeout<br><sub></sub> | <sub>aSeconds: Smallint; // Number of seconds</sub> | <sub></sub> |
| 21 | StringToEnum<TEnum><br><sub></sub> | <sub>aString: String; // Enum value name</sub> | <sub>TEnum // Returns the enum value from a string</sub> |
