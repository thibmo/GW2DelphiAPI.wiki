***
This page is still WIP
***

####API reference

| Ver<br>sion | Description | Parameters<br>and types | Returns |
| ------- | --------------- | -------------------- | ------- |
| 37 | Account.GetAccount<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TGW2Account // Returns the account info</sub> |
| 41 | Account.GetAchievements<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TGW2AccountAchievementArray // Returns an array of account achievements</sub> |
| 42 | Account.GetBank<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TGW2AccountBankItemArray // Returns an array of account bank items</sub> |
| 44 | Account.GetDyes<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TIntegerArray // Returns an array dye IDs</sub> |
| 45 | Account.GetFinishers<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TGW2AccountFinisherArray // Returns an array of finishers</sub> |
| 46 | Account.GetInventory<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TGW2AccountInventoryItemArray // Returns an array of Inventory items</sub> |
| 49 | Account.GetMasteries<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TGW2AccountMasteryArray // Returns an array of masteries</sub> |
| 48 | Account.GetMaterials<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TGW2AccountMaterialArray // Returns an array of materials</sub> |
| 50 | Account.GetMinis<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TIntegerArray // Returns an array mini IDs</sub> |
| 51 | Account.GetOutfits<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TIntegerArray // Returns an array mini IDs</sub> |
| 52 | Account.GetRecipes<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TIntegerArray // Returns an array recipe IDs</sub> |
| 53 | Account.GetSkins<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TIntegerArray // Returns an array skin IDs</sub> |
| 54 | Account.GetTitles<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TIntegerArray // Returns an array skin IDs</sub> |
| 55 | Account.GetWallet<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aState: TStateHoler; // The API state object</sub> | <sub>TGW2AccountWalletItemArray // Returns an array of wallet items</sub> |
| 56 | Achievements.GetAchievementIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>TIntegerArray // Returns an array achievement IDs</sub> |
| 56 | Achievements.GetAchievements<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids and lang)</sub> | <sub>TGW2AchievementArray // Returns an array of achievements</sub> |
| 9 | GW2API.Authenticate<br><sub> Sets the security token for this API session</sub> | <sub>aAuthString: String; // The API auth string</sub> | <sub>string // Returns an error or string of permissions</sub> |
| 9 | GW2API.SetTimeout<br><sub> Sets the read/write timeout for the websocket</sub> | <sub>aSeconds: Smallint; // Number of seconds</sub> | <sub></sub> |
| 9 | Misc.GetBuild<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>TGW2Version // Returns the GW2 build number</sub> |
| 12 | Misc.GetColorIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>TIntegerArray // Returns an array of color IDs</sub> |
| 12 | Misc.GetColors<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids and lang)</sub> | <sub>TGW2ColorArray // Returns an array of color objects</sub> |
| 28 | Misc.GetCurrencies<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids and lang)</sub> | <sub>TGW2CurrencyArray // Returns an array of currency objects</sub> |
| 28 | Misc.GetCurrencyIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>TIntegerArray // Returns an array of currency IDs</sub> |
| 29 | Misc.GetFileIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>array of string // Returns an array of file IDs</sub> |
| 29 | Misc.GetFiles<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids)</sub> | <sub>TGW2FileArray // Returns an array of file objects</sub> |
| 30 | Misc.GetMiniIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>TIntegerArray // Returns an array of Mini IDs</sub> |
| 30 | Misc.GetMinis<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids and lang)</sub> | <sub>TGW2MiniArray // Returns an array of Mini objects</sub> |
| 10 | Misc.GetQuagganIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>array of string // Returns an array of Quaggan IDs</sub> |
| 23 | Misc.GetQuaggans<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids)</sub> | <sub>TGW2QuagganArray // Returns an array of Quaggan objects</sub> |
| 25 | Misc.GetWorldIDs<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object</sub> | <sub>TIntegerArray // Returns an array of world IDs</sub> |
| 25 | Misc.GetWorlds<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aParams: array of TUrlParam; // The parameters (ids and lang)</sub> | <sub>TGW2WorldArray // Returns an array of world objects</sub> |
| 36 | Utils.ArrContains<br><sub></sub> | <sub>aArr: array of Integer; // The array to check <br> aValue: Integer; // The value to search</sub> | <sub>Boolean // True if the value exists</sub> |
| 36 | Utils.ArrContains<br><sub></sub> | <sub>aArr: array of string; // The array to check <br> aValue: String; // The value to search</sub> | <sub>Boolean // True if the value exists</sub> |
| 21 | Utils.EnumToInt<TEnum><br><sub></sub> | <sub>aEnumValue: TEnum; // Enum value</sub> | <sub>Integer // Returns the value of an enum value as a Integer</sub> |
| 21 | Utils.EnumToString<TEnum><br><sub></sub> | <sub>aEnumValue: TEnum; // Enum value</sub> | <sub>string // Returns the name of an enum value as a string</sub> |
| 21 | Utils.GetTokenInfo<br><sub></sub> | <sub>aWebHandler: TWebHandler; // The API webhandler object <br> aAuthStr: String; // The API auth string</sub> | <sub>TGW2Token // Returns an API security token</sub> |
| 21 | Utils.StringToEnum<TEnum><br><sub></sub> | <sub>aString: String; // Enum value name</sub> | <sub>TEnum // Returns the enum value from a string</sub> |
| 15 | WebHandler.FetchAuthEndpoint<br><sub> Retrieve the raw reply of a specific API version and function with parameters and authentication</sub> | <sub>aVersion: TAPIVersion; // The API version enum value <br> aFunction: TAPIFunction; // The API function enum value <br> aParams: array of TUrlParam; // An array of parameters, these can be IDs and Language codes <br> aAuthString: String; // Your API auth string</sub> | <sub>string // Returns the full reply in plain-text</sub> |
| 32 | WebHandler.FetchAuthEndpoint<T><br><sub> Retrieve the raw reply of a specific API version and function with parameters and authentication</sub> | <sub>aVersion: TAPIVersion; // The API version enum value <br> aFunction: TAPIFunction; // The API function enum value <br> aParams: array of TUrlParam; // An array of parameters, these can be IDs and Language codes <br> aAuthString: String; // Your API auth string</sub> | <sub>T // Returns the full reply as an object</sub> |
| 9 | WebHandler.FetchEndpoint<br><sub> Retrieve the raw reply of a specific API version and function with parameters</sub> | <sub>aVersion: TAPIVersion; // The API version enum value <br> aFunction: TAPIFunction; // The API function enum value <br> aParams: array of TUrlParam; // An array of parameters, these can be IDs and Language codes</sub> | <sub>string // Returns the full reply in plain-text</sub> |
| 32 | WebHandler.FetchEndpoint<T><br><sub> Retrieve the raw reply of a specific API version and function with parameters</sub> | <sub>aVersion: TAPIVersion; // The API version enum value <br> aFunction: TAPIFunction; // The API function enum value <br> aParams: array of TUrlParam; // An array of parameters, these can be IDs and Language codes</sub> | <sub>T // Returns the full reply as an object</sub> |
| 9 | WebHandler.FetchRawEndpoint<br><sub> Retrieve the raw reply of a specific URL</sub> | <sub>aUrl: String; // The complete URL that you wish to call</sub> | <sub>string // Returns the full reply in plain-text</sub> |
| 32 | WebHandler.FetchRawEndpoint<T><br><sub> Retrieve the raw reply of a specific URL</sub> | <sub>aUrl: String; // The complete URL that you wish to call</sub> | <sub>T // Returns the full reply as an object</sub> |
