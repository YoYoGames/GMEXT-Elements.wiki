<a id="top"></a>

# **Application**

The Application endpoints.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_create_application](elements_application#elements_create_application)
* [elements_create_facebook_application_configuration](elements_application#elements_create_facebook_application_configuration)
* [elements_create_firebase_application_configuration](elements_application#elements_create_firebase_application_configuration)
* [elements_create_google_play_application_configuration](elements_application#elements_create_google_play_application_configuration)
* [elements_create_ios_application_configuration](elements_application#elements_create_ios_application_configuration)
* [elements_create_matchmaking_application_configuration](elements_application#elements_create_matchmaking_application_configuration)
* [elements_create_oculus_application_configuration](elements_application#elements_create_oculus_application_configuration)
* [elements_create_psn_application_configuration](elements_application#elements_create_psn_application_configuration)
* [elements_create_steam_application_configuration](elements_application#elements_create_steam_application_configuration)
* [elements_delete_application](elements_application#elements_delete_application)
* [elements_delete_facebook_application_configuration](elements_application#elements_delete_facebook_application_configuration)
* [elements_delete_firebase_application_configuration](elements_application#elements_delete_firebase_application_configuration)
* [elements_delete_google_play_application_configuration](elements_application#elements_delete_google_play_application_configuration)
* [elements_delete_ios_application_configuration](elements_application#elements_delete_ios_application_configuration)
* [elements_delete_matchmaking_application_configuration](elements_application#elements_delete_matchmaking_application_configuration)
* [elements_delete_oculus_application_configuration](elements_application#elements_delete_oculus_application_configuration)
* [elements_delete_psn_application_configuration](elements_application#elements_delete_psn_application_configuration)
* [elements_delete_steam_application_configuration](elements_application#elements_delete_steam_application_configuration)
* [elements_get_application](elements_application#elements_get_application)
* [elements_get_application_profiles](elements_application#elements_get_application_profiles)
* [elements_get_applications](elements_application#elements_get_applications)
* [elements_get_facebook_application_configuration](elements_application#elements_get_facebook_application_configuration)
* [elements_get_firebase_application_configuration](elements_application#elements_get_firebase_application_configuration)
* [elements_get_google_play_application_configuration](elements_application#elements_get_google_play_application_configuration)
* [elements_get_ios_application_configuration](elements_application#elements_get_ios_application_configuration)
* [elements_get_matchmaking_application_configuration](elements_application#elements_get_matchmaking_application_configuration)
* [elements_get_oculus_application_configuration](elements_application#elements_get_oculus_application_configuration)
* [elements_get_psn_application_configuration](elements_application#elements_get_psn_application_configuration)
* [elements_get_steam_application_configuration](elements_application#elements_get_steam_application_configuration)
* [elements_update_application](elements_application#elements_update_application)
* [elements_update_facebook_application_configuration](elements_application#elements_update_facebook_application_configuration)
* [elements_update_firebase_application_configuration](elements_application#elements_update_firebase_application_configuration)
* [elements_update_google_play_application_configuration](elements_application#elements_update_google_play_application_configuration)
* [elements_update_ios_application_configuration](elements_application#elements_update_ios_application_configuration)
* [elements_update_matchmaking_application_configuration](elements_application#elements_update_matchmaking_application_configuration)
* [elements_update_oculus_application_configuration](elements_application#elements_update_oculus_application_configuration)
* [elements_update_product_bundle_for_google_play_application_configuration](elements_application#elements_update_product_bundle_for_google_play_application_configuration)
* [elements_update_product_bundle_for_ios_application_configuration](elements_application#elements_update_product_bundle_for_ios_application_configuration)
* [elements_update_psn_application_configuration](elements_application#elements_update_psn_application_configuration)
* [elements_update_steam_application_configuration](elements_application#elements_update_steam_application_configuration)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_application

Gets the metadata for a single application.  This may include more specific details not available in the bulk-get or fetch operation.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_application(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsCreateApplicationRequest](elements_schemas#elementscreateapplicationrequest)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsApplication](elements_schemas#elementsapplication) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_facebook_application_configuration

Creates a new Facebook ApplicationConfiguration with the specific ID or application.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_facebook_application_configuration(_application_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsFacebookApplicationConfiguration](elements_schemas#elementsfacebookapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsFacebookApplicationConfiguration](elements_schemas#elementsfacebookapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_firebase_application_configuration

Creates a new Firebase ApplicationConfiguration with the specific ID or application.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_firebase_application_configuration(_application_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsFirebaseApplicationConfiguration](elements_schemas#elementsfirebaseapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsFirebaseApplicationConfiguration](elements_schemas#elementsfirebaseapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_google_play_application_configuration

Creates a new GooglePlay ApplicationConfiguration with the specific ID or application.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_google_play_application_configuration(_application_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsGooglePlayApplicationConfiguration](elements_schemas#elementsgoogleplayapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsGooglePlayApplicationConfiguration](elements_schemas#elementsgoogleplayapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_ios_application_configuration

Creates a new iOS ApplicationConfiguration with the specific ID or application.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_ios_application_configuration(_application_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsIosApplicationConfiguration](elements_schemas#elementsiosapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsIosApplicationConfiguration](elements_schemas#elementsiosapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_matchmaking_application_configuration

Creates a new iOS ApplicationConfiguration with the specific ID or application.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_matchmaking_application_configuration(_application_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsMatchmakingApplicationConfiguration](elements_schemas#elementsmatchmakingapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsMatchmakingApplicationConfiguration](elements_schemas#elementsmatchmakingapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_oculus_application_configuration

Creates a new Oculus ApplicationConfiguration with the specific ID or application.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_oculus_application_configuration(_application_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsOculusApplicationConfiguration](elements_schemas#elementsoculusapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsOculusApplicationConfiguration](elements_schemas#elementsoculusapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_psn_application_configuration

Creates a new PSN ApplicationConfiguration with the specific ID or application.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_psn_application_configuration(_application_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsPSNApplicationConfiguration](elements_schemas#elementspsnapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsPSNApplicationConfiguration](elements_schemas#elementspsnapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_steam_application_configuration

Creates a new Steam ApplicationConfiguration for the specified application.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_steam_application_configuration(_application_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsSteamApplicationConfiguration](elements_schemas#elementssteamapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsSteamApplicationConfiguration](elements_schemas#elementssteamapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_application

Deletes a specific application known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_application(_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_facebook_application_configuration

Deletes an existing Facebook Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_facebook_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_firebase_application_configuration

Deletes an existing Firebase Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_firebase_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_google_play_application_configuration

Deletes an existing Google Play Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_google_play_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_ios_application_configuration

Deletes an existing iOS Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_ios_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_matchmaking_application_configuration

Deletes an existing iOS Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_matchmaking_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_oculus_application_configuration

Deletes an existing Oculus Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_oculus_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_psn_application_configuration

Deletes an existing PSN Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_psn_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_steam_application_configuration

Deletes an existing Steam application configuration if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_steam_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[Any](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_application

Gets the metadata for a single application.  This may include more specific details not available in the bulk-get or fetch operation.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_application(_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsApplication](elements_schemas#elementsapplication) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_application_profiles

Searches all instances of ApplicationProfiles associated with  the application.  The search query may be a full text search.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_application_profiles(_application_name_or_id, _offset=undefined, _count=undefined, _search=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_search|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsPaginationApplicationConfiguration](elements_schemas#elementspaginationapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_applications

Performs a full-text search of all applications known to the server.  As with other full-text endpoints this allows for pagination and offset.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_applications(_offset=undefined, _count=undefined, _search=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_search|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsPaginationApplication](elements_schemas#elementspaginationapplication) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_facebook_application_configuration

Gets a single Facebook application based on unique name or ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_facebook_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsFacebookApplicationConfiguration](elements_schemas#elementsfacebookapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_firebase_application_configuration

Gets a single Firebase application based on unique name or ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_firebase_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsFirebaseApplicationConfiguration](elements_schemas#elementsfirebaseapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_google_play_application_configuration

Gets a single Google Play application based on unique name or ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_google_play_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsGooglePlayApplicationConfiguration](elements_schemas#elementsgoogleplayapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_ios_application_configuration

Gets a single iOS application based on unique name or ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_ios_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsIosApplicationConfiguration](elements_schemas#elementsiosapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_matchmaking_application_configuration

Gets a single iOS application based on unique name or ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_matchmaking_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsMatchmakingApplicationConfiguration](elements_schemas#elementsmatchmakingapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_oculus_application_configuration

Gets a single Oculus application based on unique name or ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_oculus_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsOculusApplicationConfiguration](elements_schemas#elementsoculusapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_psn_application_configuration

Gets a single PSN application based on unique name or ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_psn_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsPSNApplicationConfiguration](elements_schemas#elementspsnapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_steam_application_configuration

Gets a single Steam application configuration based on unique name or ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_steam_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsSteamApplicationConfiguration](elements_schemas#elementssteamapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_application

Performs an update to an existing application known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_application(_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsUpdateApplicationRequest](elements_schemas#elementsupdateapplicationrequest)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsApplication](elements_schemas#elementsapplication) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_facebook_application_configuration

Updates an existing Facebook Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_facebook_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsFacebookApplicationConfiguration](elements_schemas#elementsfacebookapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsFacebookApplicationConfiguration](elements_schemas#elementsfacebookapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_firebase_application_configuration

Updates an existing Firebase Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_firebase_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsFirebaseApplicationConfiguration](elements_schemas#elementsfirebaseapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsFirebaseApplicationConfiguration](elements_schemas#elementsfirebaseapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_google_play_application_configuration

Updates an existing Google Play Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_google_play_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsGooglePlayApplicationConfiguration](elements_schemas#elementsgoogleplayapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsGooglePlayApplicationConfiguration](elements_schemas#elementsgoogleplayapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_ios_application_configuration

Updates an existing iOS Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_ios_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsIosApplicationConfiguration](elements_schemas#elementsiosapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsIosApplicationConfiguration](elements_schemas#elementsiosapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_matchmaking_application_configuration

Updates an existing iOS Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_matchmaking_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsMatchmakingApplicationConfiguration](elements_schemas#elementsmatchmakingapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsMatchmakingApplicationConfiguration](elements_schemas#elementsmatchmakingapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_oculus_application_configuration

Updates an existing Oculus Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_oculus_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsOculusApplicationConfiguration](elements_schemas#elementsoculusapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsOculusApplicationConfiguration](elements_schemas#elementsoculusapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_product_bundle_for_google_play_application_configuration

Updates the ProductBundle for the given ApplicationConfiguration

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_product_bundle_for_google_play_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [ElementsProductBundle](elements_schemas#elementsproductbundle)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsApplicationConfiguration](elements_schemas#elementsapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_product_bundle_for_ios_application_configuration

Updates the ProductBundle for the given ApplicationConfiguration

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_product_bundle_for_ios_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [ElementsProductBundle](elements_schemas#elementsproductbundle)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsApplicationConfiguration](elements_schemas#elementsapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_psn_application_configuration

Updates an existing PSN Application profile if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_psn_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsPSNApplicationConfiguration](elements_schemas#elementspsnapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsPSNApplicationConfiguration](elements_schemas#elementspsnapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_steam_application_configuration

Updates an existing Steam application configuration if it is known to the server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_steam_application_configuration(_application_name_or_id, _application_configuration_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_application_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_application_configuration_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsSteamApplicationConfiguration](elements_schemas#elementssteamapplicationconfiguration)|The body to be included in the http request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Callback with signature (status, data, request).|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)



|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsSteamApplicationConfiguration](elements_schemas#elementssteamapplicationconfiguration) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---
