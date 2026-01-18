<a id="top"></a>

# **Notification**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_notification_create_fcm_registration](notification#elements_notification_create_fcm_registration)
* [elements_notification_update_registration](notification#elements_notification_update_registration)
* [elements_notification_delete_fcm_registration](notification#elements_notification_delete_fcm_registration)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_notification_create_fcm_registration

> **Elements Operation**: [createFcmRegistration](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/createFcmRegistration)

Supplying FCM registration token, this function will create a new token based on the information supplied to the endpoint. The response will contain the token as it was written to the database. Clients may subsequently update the token string with new values as they are issued by Firebase.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_notification_create_fcm_registration(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsFCMRegistration](elements_rest_schemas#elementsfcmregistration)|The body to be included in the HTTP request.|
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
|_data|[ElementsFCMRegistration](elements_rest_schemas#elementsfcmregistration)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_notification_update_registration

> **Elements Operation**: [updateRegistration](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/updateRegistration)

Supplying FCM registration token, this will update the token string with the supplied values. Clients may update the same registration with a different token issued with Firebase if they wish to simply retain the association with the

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_notification_update_registration(_fcm_registration_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_fcm_registration_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the token stored in the database.|
|_body|[ElementsFCMRegistration](elements_rest_schemas#elementsfcmregistration)|The body to be included in the HTTP request.|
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
|_data|[ElementsFCMRegistration](elements_rest_schemas#elementsfcmregistration)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_notification_delete_fcm_registration

> **Elements Operation**: [deleteFCMRegistration](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/deleteFCMRegistration)

This function deletes the given FCM registration.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_notification_delete_fcm_registration(_fcm_registration_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_fcm_registration_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of the token stored in the database.|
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