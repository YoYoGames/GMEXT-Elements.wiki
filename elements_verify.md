<a id="top"></a>

# **Verify**

The Verify endpoints.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_complete_verification](elements_verify#elements_complete_verification)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_complete_verification

Completes email verification by consuming the single-use token from a verification link. Moves the associated UID status to VERIFIED.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_complete_verification(_token=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)||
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
|_data|[ElementsUserUid](elements_schemas#elementsuseruid) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---
