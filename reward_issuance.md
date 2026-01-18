<a id="top"></a>

# **Reward Issuance**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_reward_issuance_get_reward_issuance](reward_issuance#elements_reward_issuance_get_reward_issuance)
* [elements_reward_issuance_get_reward_issuances](reward_issuance#elements_reward_issuance_get_reward_issuances)
* [elements_reward_issuance_redeem_reward_issuance](reward_issuance#elements_reward_issuance_redeem_reward_issuance)
* [elements_reward_issuance_redeem_reward_issuances](reward_issuance#elements_reward_issuance_redeem_reward_issuances)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_reward_issuance_get_reward_issuance

> **Elements Operation**: [getRewardIssuance](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getRewardIssuance)

This function retrieves a single RewardIssuance (${Struct.ElementsRewardIssuance}) by ID.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_reward_issuance_get_reward_issuance(_reward_issuance_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_reward_issuance_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the RewardIssuance.|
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
|_data|[ElementsRewardIssuance](elements_rest_schemas#elementsrewardissuance)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_reward_issuance_get_reward_issuances

> **Elements Operation**: [getRewardIssuances](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getRewardIssuances)

This function retrieves the current user's reward issuances, optionally filtered by the given state.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_reward_issuance_get_reward_issuances(_offset=undefined, _count=undefined, _states=undefined, _tags=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the first result to return in the page.|
|_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of results to return in the page.|
|_states|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|( one of: `"ISSUED"` | `"REDEEMED"`).|
|_tags|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array specifying tags (see [tags Property](https://namazustudios.com/docs/getting-started/general-concepts/#h-tags-property)).|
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
|_data|[ElementsPaginationRewardIssuance](elements_rest_schemas#elementspaginationrewardissuance)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_reward_issuance_redeem_reward_issuance

> **Elements Operation**: [redeemRewardIssuance](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/redeemRewardIssuance)

This function redeems a RewardIssuance.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_reward_issuance_redeem_reward_issuance(_reward_issuance_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_reward_issuance_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the RewardIssuance.|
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
|_data|[ElementsRewardIssuanceRedemptionResult](elements_rest_schemas#elementsrewardissuanceredemptionresult)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_reward_issuance_redeem_reward_issuances

> **Elements Operation**: [redeemRewardIssuances](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/redeemRewardIssuances)

This function redeems the given list of RewardIssuances.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_reward_issuance_redeem_reward_issuances(_body=undefined, _content_type=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The body to be included in the HTTP request.|
|_content_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The type of the body (this will be used by the mapper to convert the body argument to the correct type).|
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
|_data|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [ElementsRewardIssuanceRedemptionResult](elements_rest_schemas#elementsrewardissuanceredemptionresult)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>