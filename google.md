<a id="top"></a>

# **Google**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_google_upload_google_play_iap_purchase](google#elements_google_upload_google_play_iap_purchase)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_google_upload_google_play_iap_purchase

> **Elements Operation**: [uploadGooglePlayIapPurchase](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/uploadGooglePlayIapPurchase)

This function uploads Google Play IAP Receipt data (package name, product ID and Google Play-issued purchase token). Returns an array of ${Struct.ElementsRewardIssuance}, some or all of which may be already redeemed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_google_upload_google_play_iap_purchase(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsCreateGooglePlayIapReceipt](elements_rest_schemas#elementscreategoogleplayiapreceipt)|The body to be included in the HTTP request.|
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