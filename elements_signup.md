<a id="top"></a>

# **Signup**

The Signup endpoints.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_sign_up_user](elements_signup#elements_sign_up_user)
* [elements_sign_up_user_and_create_session](elements_signup#elements_sign_up_user_and_create_session)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_sign_up_user

Supplying the user create request object, this will create a new user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_sign_up_user(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsUserCreateRequest](elements_schemas#elementsusercreaterequest)|The body to be included in the http request.|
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
|_data|[ElementsUserCreateResponse](elements_schemas#elementsusercreateresponse) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_sign_up_user_and_create_session

Supplying the UserCreateRequest object, this will create a new user and create a session for it.  If any Profiles are supplied, the first one will be selected for the session creation.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_sign_up_user_and_create_session(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsUserCreateRequest](elements_schemas#elementsusercreaterequest)|The body to be included in the http request.|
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
|_data|[ElementsSessionCreation](elements_schemas#elementssessioncreation) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|_request|[ElementsRequest](elements_schemas#elementsrequest)||

<br>


---
