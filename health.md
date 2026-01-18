<a id="top"></a>

# **Health**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_health_get_server_health](health#elements_health_get_server_health)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_health_get_server_health

> **Elements Operation**: [getServerHealth](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getServerHealth)

This function performs the health check for the server. What this actually does is deployment and implementation specific. However, any successful response code should indicate that the service is capable of servicing requests. Any unsuccessful error codes should indicate that the instance has internal issues and should be taken offline.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_health_get_server_health(_callback=undefined)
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
|_data|[ElementsHealthStatus](elements_rest_schemas#elementshealthstatus)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>