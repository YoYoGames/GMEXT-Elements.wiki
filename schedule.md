<a id="top"></a>

# **Schedule**

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [elements_schedule_get_schedule_events](schedule#elements_schedule_get_schedule_events)
* [elements_schedule_create_schedule_event](schedule#elements_schedule_create_schedule_event)
* [elements_schedule_get_schedule_event_by_name_or_id](schedule#elements_schedule_get_schedule_event_by_name_or_id)
* [elements_schedule_update_schedule_event](schedule#elements_schedule_update_schedule_event)
* [elements_schedule_delete_schedule_event](schedule#elements_schedule_delete_schedule_event)
* [elements_schedule_get_schedule_progresses](schedule#elements_schedule_get_schedule_progresses)
* [elements_schedule_get_schedules](schedule#elements_schedule_get_schedules)
* [elements_schedule_create_schedule](schedule#elements_schedule_create_schedule)
* [elements_schedule_get_schedule_by_name_or_id](schedule#elements_schedule_get_schedule_by_name_or_id)
* [elements_schedule_update_schedule](schedule#elements_schedule_update_schedule)
* [elements_schedule_delete_schedule](schedule#elements_schedule_delete_schedule)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_get_schedule_events

> **Elements Operation**: [getScheduleEvents](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getScheduleEvents)

This function searches all schedules in the system and returns a number of matches against the given search filter, delimited by the offset and count.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_get_schedule_events(_schedule_name_or_id, _offset=undefined, _count=undefined, _tags=undefined, _search=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_schedule_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or ID of the schedule.|
|_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the first result to return in the page.|
|_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of results to return in the page.|
|_tags|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array specifying tags (see [tags Property](https://namazustudios.com/docs/getting-started/general-concepts/#h-tags-property)).|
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
|_data|[ElementsPaginationScheduleEvent](elements_rest_schemas#elementspaginationscheduleevent)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_create_schedule_event

> **Elements Operation**: [createScheduleEvent](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/createScheduleEvent)

Supplying a schedule object, this function will create a new schedule with a newly assigned unique ID. The ScheduleEvent representation returned in the response body is a representation of the ScheduleEvent as persisted with a unique identifier assigned and with its fields properly normalized. The supplied schedule object submitted with the request must have a name property that is unique across all items.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_create_schedule_event(_schedule_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_schedule_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or ID of the schedule.|
|_body|[ElementsCreateScheduleEventRequest](elements_rest_schemas#elementscreatescheduleeventrequest)|The body to be included in the HTTP request.|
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
|_data|[ElementsScheduleEvent](elements_rest_schemas#elementsscheduleevent)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_get_schedule_event_by_name_or_id

> **Elements Operation**: [getScheduleEventByNameOrId](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getScheduleEventByNameOrId)

This function looks up a schedule by the passed in identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_get_schedule_event_by_name_or_id(_schedule_name_or_id, _schedule_event_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_schedule_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or ID of the schedule.|
|_schedule_event_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The event ID.|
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
|_data|[ElementsScheduleEvent](elements_rest_schemas#elementsscheduleevent)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_update_schedule_event

> **Elements Operation**: [updateScheduleEvent](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/updateScheduleEvent)

Supplying a schedule, this function will update the ScheduleEvent identified by the name or ID in the path with contents from the passed in request body.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_update_schedule_event(_schedule_name_or_id, _schedule_event_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_schedule_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or ID of the schedule.|
|_schedule_event_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The event ID.|
|_body|[ElementsUpdateScheduleEventRequest](elements_rest_schemas#elementsupdatescheduleeventrequest)|The body to be included in the HTTP request.|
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
|_data|[ElementsScheduleEvent](elements_rest_schemas#elementsscheduleevent)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_delete_schedule_event

> **Elements Operation**: [deleteScheduleEvent](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/deleteScheduleEvent)

This function deletes a schedule by the passed in identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_delete_schedule_event(_schedule_name_or_id, _schedule_event_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_schedule_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or ID of the schedule.|
|_schedule_event_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The event ID.|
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

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_get_schedule_progresses

> **Elements Operation**: [getScheduleProgresses](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getScheduleProgresses)

This function fetches all current assignments to the currently logged-in profile.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_get_schedule_progresses(_schedule_name_or_id, _offset=undefined, _count=undefined, _tags=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_schedule_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or ID of the schedule.|
|_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the first result to return in the page.|
|_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of results to return in the page.|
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
|_data|[ElementsPaginationProgress](elements_rest_schemas#elementspaginationprogress)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_get_schedules

> **Elements Operation**: [getSchedules](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getSchedules)

This function searches all schedules in the system and returns a number of matches against the given search filter, delimited by the offset and count.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_get_schedules(_offset=undefined, _count=undefined, _tags=undefined, _search=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_offset|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offset of the first result to return in the page.|
|_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of results to return in the page.|
|_tags|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array specifying tags (see [tags Property](https://namazustudios.com/docs/getting-started/general-concepts/#h-tags-property)).|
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
|_data|[ElementsPaginationSchedule](elements_rest_schemas#elementspaginationschedule)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_create_schedule

> **Elements Operation**: [createSchedule](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/createSchedule)

Supplying a schedule object, this function will create a new schedule with a newly assigned unique ID. The Schedule representation returned in the response body is a representation of the Schedule as persisted with a unique identifier assigned and with its fields properly normalized. The supplied schedule object submitted with the request must have a name property that is unique across all items.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_create_schedule(_body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_body|[ElementsCreateScheduleRequest](elements_rest_schemas#elementscreateschedulerequest)|The body to be included in the HTTP request.|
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
|_data|[ElementsSchedule](elements_rest_schemas#elementsschedule)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_get_schedule_by_name_or_id

> **Elements Operation**: [getScheduleByNameOrId](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/getScheduleByNameOrId)

This function looks up a schedule by the passed in identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_get_schedule_by_name_or_id(_schedule_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_schedule_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or ID of the schedule.|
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
|_data|[ElementsSchedule](elements_rest_schemas#elementsschedule)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_update_schedule

> **Elements Operation**: [updateSchedule](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/updateSchedule)

Supplying a schedule, this will update the Schedule identified by the name or ID in the path with contents from the passed in request body.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_update_schedule(_schedule_name_or_id, _body=undefined, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_schedule_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or ID of the schedule.|
|_body|[ElementsUpdateScheduleRequest](elements_rest_schemas#elementsupdateschedulerequest)|The body to be included in the HTTP request.|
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
|_data|[ElementsSchedule](elements_rest_schemas#elementsschedule)||
|_request|[ElementsRequest](elements_rest_schemas#elementsrequest)||

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_schedule_delete_schedule

> **Elements Operation**: [deleteSchedule](https://namazustudios.com/rest/api/?version=3.3.10/#/operations/deleteSchedule)

This function deletes a schedule by the passed in identifier.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> elements_schedule_delete_schedule(_schedule_name_or_id, _callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|_schedule_name_or_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name or ID of the schedule.|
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