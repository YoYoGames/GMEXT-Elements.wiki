<a id="top"></a>

# **Match**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_match_get_matches](match#elements_match_get_matches)
* [elements_match_create_match](match#elements_match_create_match)
* [elements_match_get_match](match#elements_match_get_match)
* [elements_match_delete_match](match#elements_match_delete_match)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_match_get_matches

> **Elements Operation**: [getMatches](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getMatches)

This function lists all matches available. Under most circumstances, this will require that a profile be made available to the request. The server may choose to return an error if no suitable profile can be determined.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_match_get_matches(_offset=undefined, _count=undefined, _search=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the first result to return in the page.|
|_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of results to return in the page.|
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
|_data|[ElementsPaginationMatch](elements_rest_schemas#elementspaginationmatch)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_match_create_match

> **Elements Operation**: [createMatch](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/createMatch)

This function accepts an instance of Match, effectively requesting that the server find a suitable opponent for a game. As other suitable players create matches the created match object may be updated as a suitable opponent is found. The client must poll matches for updates and react accordingly.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_match_create_match(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsMatch](elements_rest_schemas#elementsmatch)|The body to be included in the HTTP request.|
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
|_data|[ElementsMatch](elements_rest_schemas#elementsmatch)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_match_get_match

> **Elements Operation**: [getMatch](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getMatch)

This function gets a specific match given the match's unique ID. Additionally, it is possible to instruct the API to wait for a period of time before sending the response. The request will intentionally hang until the requested Match with ID has been updated in the database.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_match_get_match(_match_id, _social_engine_long_poll_timeout=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_match_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the match.|
|_social_engine_long_poll_timeout|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum amount time the server will wait until a request returns a default set of data for long polling. Specifying a zero will request that the server wait indefinitely until responding. Though, the server may enforce a practical upper limit on the amount of time it takes to return. Omitting this header will prompt the server to treat the request as a normal request.|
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
|_data|[ElementsMatch](elements_rest_schemas#elementsmatch)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_match_delete_match

> **Elements Operation**: [deleteMatch](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/deleteMatch)

This function deletes and permanently removes the Match from the server. This effectively will cancel any pending request for a match. If a game is currently being played against the match, the server may reject the request to delete the match until the game concludes.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_match_delete_match(_match_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_match_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the match.|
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
|_data|[Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>