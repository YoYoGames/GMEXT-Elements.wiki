<a id="top"></a>

# **Save Data**

The Save Data endpoints.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_create_save_document](elements_save_data#elements_create_save_document)
* [elements_delete_save_document](elements_save_data#elements_delete_save_document)
* [elements_get_profile_save_data_document_by_slot](elements_save_data#elements_get_profile_save_data_document_by_slot)
* [elements_get_save_data_document](elements_save_data#elements_get_save_data_document)
* [elements_get_save_data_documents](elements_save_data#elements_get_save_data_documents)
* [elements_get_user_save_data_document_by_slot](elements_save_data#elements_get_user_save_data_document_by_slot)
* [elements_update_save_document](elements_save_data#elements_update_save_document)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_create_save_document

Gets a single save data document.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_create_save_document(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsCreateSaveDataDocumentRequest](elements_schemas#elementscreatesavedatadocumentrequest)|The body to be included in the http request.|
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
|_data|[ElementsSaveDataDocument](elements_schemas#elementssavedatadocument) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_delete_save_document

Deletes a save data document

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_delete_save_document(_save_data_document_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_save_data_document_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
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

# elements_get_profile_save_data_document_by_slot

Gets a single save data document based on Profile ID and slot. This is a convenience method whichallows the client to fetch a save data based on slot an profile id.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_profile_save_data_document_by_slot(_profile_id, _slot, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_profile_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_slot|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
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
|_data|[ElementsSaveDataDocument](elements_schemas#elementssavedatadocument) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_save_data_document

Gets a single save data document

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_save_data_document(_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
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
|_data|[ElementsSaveDataDocument](elements_schemas#elementssavedatadocument) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_save_data_documents

Gets all save data documents available to the user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_save_data_documents(_offset=undefined, _count=undefined, _user_id=undefined, _profile_id=undefined, _search=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_profile_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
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
|_data|[ElementsPaginationSaveDataDocument](elements_schemas#elementspaginationsavedatadocument) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_get_user_save_data_document_by_slot

Gets a single save data document based on UserID and slot. This is a convenience method whichallows the client to fetch a save data based on slot an user id.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_get_user_save_data_document_by_slot(_user_id, _slot, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_slot|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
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
|_data|[ElementsSaveDataDocument](elements_schemas#elementssavedatadocument) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_update_save_document

Gets a single save data document.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_update_save_document(_save_data_document_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_save_data_document_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
|_body|[ElementsUpdateSaveDataDocumentRequest](elements_schemas#elementsupdatesavedatadocumentrequest)|The body to be included in the http request.|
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
|_data|[ElementsSaveDataDocument](elements_schemas#elementssavedatadocument) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---
