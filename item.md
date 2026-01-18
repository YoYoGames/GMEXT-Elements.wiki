<a id="top"></a>

# **Item**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_item_get_items](item#elements_item_get_items)
* [elements_item_create_item](item#elements_item_create_item)
* [elements_item_get_item_by_identifier](item#elements_item_get_item_by_identifier)
* [elements_item_update_item](item#elements_item_update_item)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_item_get_items

> **Elements Operation**: [getItems](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getItems)

This function searches all items and returns all matching items (see ${Struct.ElementsItem}), filtered by the passed in search parameters. If multiple tags are specified, then all items that contain at least one of the passed in tags is returned.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_item_get_items(_offset=undefined, _count=undefined, _tags=undefined, _category=undefined, _search=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the first result to return in the page.|
|_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of results to return in the page.|
|_tags|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array specifying tags (see [tags Property](https://namazustudios.com/docs/getting-started/general-concepts/#h-tags-property)).|
|_category|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|One of two particular inventory item values: `"Fungible"` or `"Distinct"` (see [Inventory](https://namazustudios.com/docs/namazu-elements-core/features/digital-goods/#h-inventory))|
|_search|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The search filter to use.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function - with signature (status, data, request) - that will be executed upon request completion.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsPaginationItem](elements_rest_schemas#elementspaginationitem)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_item_create_item

> **Elements Operation**: [createItem](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/createItem)

Supplying an item object, this function will create a new item with a newly assigned unique ID. The Item representation returned in the response body (${Struct.ElementsItem}) is a representation of the Item as persisted with a unique identifier signed and with its fields properly normalized. The supplied item object submitted with the request must have a name property that is unique across all items.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_item_create_item(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsCreateItemRequest](elements_rest_schemas#elementscreateitemrequest)|The body to be included in the HTTP request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function - with signature (status, data, request) - that will be executed upon request completion.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsItem](elements_rest_schemas#elementsitem)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_item_get_item_by_identifier

> **Elements Operation**: [getItemByIdentifier](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getItemByIdentifier)

This function looks up an item by the passed in identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_item_get_item_by_identifier(_identifier, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_identifier|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The item identifier.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function - with signature (status, data, request) - that will be executed upon request completion.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsItem](elements_rest_schemas#elementsitem)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_item_update_item

> **Elements Operation**: [updateItem](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/updateItem)

Supplying an item, this function will update the Item identified by the identifier in the path with contents from the passed in request body.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_item_update_item(_identifier, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_identifier|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The item identifier.|
|_body|[ElementsUpdateItemRequest](elements_rest_schemas#elementsupdateitemrequest)|The body to be included in the HTTP request.|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function - with signature (status, data, request) - that will be executed upon request completion.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

|Key|Type|Description|
|----|----|----|
|_status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_data|[ElementsItem](elements_rest_schemas#elementsitem)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>