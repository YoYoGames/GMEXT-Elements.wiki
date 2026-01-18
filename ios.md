<a id="top"></a>

# **iOS**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_ios_upload_apple_iap_receipt](ios#elements_ios_upload_apple_iap_receipt)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_ios_upload_apple_iap_receipt

> **Elements Operation**: [uploadAppleIapReceipt](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/uploadAppleIapReceipt)

This function uploads an Apple IAP Receipt. Returns an array of ${Struct.ElementsRewardIssuance}, which may contain already-redeemed issuances.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_ios_upload_apple_iap_receipt(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsCreateAppleIapReceipt](elements_rest_schemas#elementscreateappleiapreceipt)|The body to be included in the HTTP request.|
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
|_data|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [ElementsRewardIssuance](elements_rest_schemas#elementsrewardissuance)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>