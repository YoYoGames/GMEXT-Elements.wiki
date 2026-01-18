<a id="top"></a>

# **Version**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_version_get_version](version#elements_version_get_version)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_version_get_version

> **Elements Operation**: [getVersion](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getVersion)

This function returns information about the current server version. This should always return the version metadata. This information is only known in packaged releases.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_version_get_version(_callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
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
|_data|[ElementsVersion](elements_rest_schemas#elementsversion)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>