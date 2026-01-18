<a id="top"></a>

# **Score**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_score_create_score](score#elements_score_create_score)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_score_create_score

> **Elements Operation**: [createScore](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/createScore)

This function posts a single score for the currently logged-in profile. Conceptually, this is creating a new resource, however the server may opt to overwrite the existing identifier if it sees fit.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_score_create_score(_leaderboard_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_leaderboard_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or id of the leaderboard.|
|_body|[ElementsScore](elements_rest_schemas#elementsscore)|The body to be included in the HTTP request.|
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
|_data|[ElementsScore](elements_rest_schemas#elementsscore)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>