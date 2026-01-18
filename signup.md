<a id="top"></a>

# **Signup**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_signup_sign_up_user](signup#elements_signup_sign_up_user)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_signup_sign_up_user

> **Elements Operation**: [signUpUser](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/signUpUser)

Supplying the user create request object, this function will create a new user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_signup_sign_up_user(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsUserCreateRequest](elements_rest_schemas#elementsusercreaterequest)|The body to be included in the HTTP request.|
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
|_data|[ElementsUserCreateResponse](elements_rest_schemas#elementsusercreateresponse)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>