<a id="top"></a>

# **Crossfire**

Namazu Crossfire provides a complete foundation for cross-platform multiplayer. It handles session discovery, matchmaking, and connection signaling, making it easy to establish direct or relayed peer connections between players. Crossfire builds on open standards like WebRTC to ensure compatibility across diverse runtimes, from native builds to browsers.

Developers can use Crossfire alongside other Elements such as Identity, Data, and Cloud Functions to deliver seamless real-time multiplayer experiences.

See: [Namazu Crossfire](https://namazustudios.com/docs/crossplay/namazu-crossfire/)

## Functions

This function these are the functions in the Crossfire module:

* [elements_crossfire_set_identity](crossfire#elements_crossfire_set_identity)
* [elements_crossfire_connect](crossfire#elements_crossfire_connect)
* [elements_crossfire_disconnect](crossfire#elements_crossfire_disconnect)
* [elements_crossfire_find_match](crossfire#elements_crossfire_find_match)
* [elements_crossfire_join_match](crossfire#elements_crossfire_join_match)
* [elements_crossfire_leave_match](crossfire#elements_crossfire_leave_match)
* [elements_crossfire_open_match](crossfire#elements_crossfire_open_match)
* [elements_crossfire_close_match](crossfire#elements_crossfire_close_match)
* [elements_crossfire_end_match](crossfire#elements_crossfire_end_match)
* [elements_crossfire_send_string_relay](crossfire#elements_crossfire_send_string_relay)
* [elements_crossfire_send_string_broadcast](crossfire#elements_crossfire_send_string_broadcast)
* [elements_crossfire_send_binary_relay](crossfire#elements_crossfire_send_binary_relay)
* [elements_crossfire_send_binary_broadcast](crossfire#elements_crossfire_send_binary_broadcast)
* [elements_crossfire_is_socket_open](crossfire#elements_crossfire_is_socket_open)
* [elements_crossfire_is_ready](crossfire#elements_crossfire_is_ready)
* [elements_crossfire_is_host](crossfire#elements_crossfire_is_host)
* [elements_crossfire_get_participants](crossfire#elements_crossfire_get_participants)
* [elements_crossfire_get_match_id](crossfire#elements_crossfire_get_match_id)
* [elements_crossfire_events_on_connected_callback](crossfire#elements_crossfire_events_on_connected_callback)
* [elements_crossfire_events_on_connection_error_callback](crossfire#elements_crossfire_events_on_connection_error_callback)
* [elements_crossfire_events_on_matched_callback](crossfire#elements_crossfire_events_on_matched_callback)
* [elements_crossfire_events_on_signal_callback](crossfire#elements_crossfire_events_on_signal_callback)
* [elements_crossfire_events_on_control_callback](crossfire#elements_crossfire_events_on_control_callback)
* [elements_crossfire_events_on_error_callback](crossfire#elements_crossfire_events_on_error_callback)
* [elements_crossfire_events_on_disconnected_callback](crossfire#elements_crossfire_events_on_disconnected_callback)
* [elements_crossfire_events_on_unknown_callback](crossfire#elements_crossfire_events_on_unknown_callback)
* [elements_crossfire_events_on_phase_changed_callback](crossfire#elements_crossfire_events_on_phase_changed_callback)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_set_identity

This function sets the Crossfire identity (profile, session key) used for matchmaking.

<br>

**Syntax:**

> ```gml
> elements_crossfire_set_identity(_profile_id, _session_key)
> ```

|Argument|Type|Description|
|----|----|----|
|_profile_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Elements profile ID for this client.|
|_session_key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The session key obtained from the Elements REST API.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_connect

This function opens the WebSocket connection to Crossfire and enters the HANDSHAKE phase.

<br>

**Syntax:**

> ```gml
> elements_crossfire_connect()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the async connect request was started, false if already connected.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_disconnect

This function closes the Crossfire WebSocket connection and resets the client phase to DISCONNECTED.

<br>

**Syntax:**

> ```gml
> elements_crossfire_disconnect()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_find_match

This function sends a FIND handshake to start matchmaking on the current connection.

<br>

**Syntax:**

> ```gml
> elements_crossfire_find_match(_configuration)
> ```

|Argument|Type|Description|
|----|----|----|
|_configuration|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The matchmaking configuration name or ID.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false if phase/identity/handshake state is invalid.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_join_match

This function sends a JOIN handshake to rejoin a known match by its match ID.

<br>

**Syntax:**

> ```gml
> elements_crossfire_join_match(_match_id)
> ```

|Argument|Type|Description|
|----|----|----|
|_match_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The match ID to rejoin.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false if phase/identity/handshake state is invalid.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_leave_match

This function sends a LEAVE control message to leave the current match.

<br>

**Syntax:**

> ```gml
> elements_crossfire_leave_match()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_open_match

This function sends an OPEN control message to allow new participants to join the match.

<br>

**Syntax:**

> ```gml
> elements_crossfire_open_match()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_close_match

This function sends a CLOSE control message to prevent new participants from joining the match.

<br>

**Syntax:**

> ```gml
> elements_crossfire_close_match()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_end_match

This function sends an END control message to terminate the current match.

<br>

**Syntax:**

> ```gml
> elements_crossfire_end_match()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_send_string_relay

This function sends a direct STRING_RELAY to a specific participant in the match.

<br>

**Syntax:**

> ```gml
> elements_crossfire_send_string_relay(_recipient_profile_id, _text, _lifecycle)
> ```

|Argument|Type|Description|
|----|----|----|
|_recipient_profile_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The profile ID of the target participant.|
|_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string payload to send.|
|_lifecycle|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The lifecycle for this message (`"ONCE"`, `"SESSION"`, or `"MATCH"`). Defaults to `"ONCE"`.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_send_string_broadcast

This function broadcasts a STRING_BROADCAST message to all other participants in the match.

<br>

**Syntax:**

> ```gml
> elements_crossfire_send_string_broadcast(_text, _lifecycle)
> ```

|Argument|Type|Description|
|----|----|----|
|_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string payload to broadcast.|
|_lifecycle|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The lifecycle for this message (`"ONCE"`, `"SESSION"`, or `"MATCH"`). Defaults to `"ONCE"`.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_send_binary_relay

This function sends a direct BINARY_RELAY to a specific participant using a base64-encoded buffer.

<br>

**Syntax:**

> ```gml
> elements_crossfire_send_binary_relay(_recipient_profile_id, _buffer, _lifecycle)
> ```

|Argument|Type|Description|
|----|----|----|
|_recipient_profile_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The profile ID of the target participant.|
|_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer whose contents will be relayed as base64.|
|_lifecycle|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The lifecycle for this message (`"ONCE"`, `"SESSION"`, or `"MATCH"`). Defaults to `"ONCE"`.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_send_binary_broadcast

This function broadcasts a BINARY_BROADCAST message to all other participants using a base64-encoded buffer.

<br>

**Syntax:**

> ```gml
> elements_crossfire_send_binary_broadcast(_buffer, _lifecycle)
> ```

|Argument|Type|Description|
|----|----|----|
|_buffer|[Buffer](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Buffers/Buffers.htm)|The buffer whose contents will be broadcast as base64.|
|_lifecycle|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The lifecycle for this message (`"ONCE"`, `"SESSION"`, or `"MATCH"`). Defaults to `"ONCE"`.|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the message was sent, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_is_socket_open

This function returns whether the underlying WebSocket is currently open (HANDSHAKE or SIGNALING).

<br>

**Syntax:**

> ```gml
> elements_crossfire_is_socket_open()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the socket is open, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_is_ready

This function returns whether the Crossfire client is fully ready (SIGNALING phase) for messaging.

<br>

**Syntax:**

> ```gml
> elements_crossfire_is_ready()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if the client is in SIGNALING phase, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_is_host

This function returns whether this client is currently the host of the match.

<br>

**Syntax:**

> ```gml
> elements_crossfire_is_host()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

True if this client is the host, false otherwise.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_get_participants

This function returns a struct of all the current participants in the match (profile_id : { connected }).

<br>

**Syntax:**

> ```gml
> elements_crossfire_get_participants()
> ```

<br>

 <br>

<br>

**Returns:**

> [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_get_match_id

This function returns the ID of a previously joined match (useful for reconnecting).

<br>

**Syntax:**

> ```gml
> elements_crossfire_get_match_id()
> ```

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Undefined](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_events_on_connected_callback

This function sets the callback invoked when the WebSocket successfully connects.

<br>

**Syntax:**

> ```gml
> elements_crossfire_events_on_connected_callback(_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call on successful socket connection.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_events_on_connection_error_callback

This function sets the callback invoked when the WebSocket connection fails.

<br>

**Syntax:**

> ```gml
> elements_crossfire_events_on_connection_error_callback(_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call on connection error.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_events_on_matched_callback

This function sets the callback invoked when a MATCHED message is received and the match is assigned.

<br>

**Syntax:**

> ```gml
> elements_crossfire_events_on_matched_callback(_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call when the client receives MATCHED.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_events_on_signal_callback

This function sets the callback invoked for signaling messages (SIGNAL_*, CONNECT/DISCONNECT, STRING/BINARY relays/broadcasts).

<br>

**Syntax:**

> ```gml
> elements_crossfire_events_on_signal_callback(_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call for incoming signal messages.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_events_on_control_callback

This function sets the callback invoked for incoming control messages (LEAVE, OPEN, CLOSE, END) if sent by the server.

<br>

**Syntax:**

> ```gml
> elements_crossfire_events_on_control_callback(_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call for incoming control messages.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_events_on_error_callback

This function sets the callback invoked when an ERROR message is received from the server.

<br>

**Syntax:**

> ```gml
> elements_crossfire_events_on_error_callback(_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call for protocol error messages.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_events_on_disconnected_callback

This function sets the callback invoked when the WebSocket disconnects.

<br>

**Syntax:**

> ```gml
> elements_crossfire_events_on_disconnected_callback(_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call on socket disconnection.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_events_on_unknown_callback

This function sets the callback invoked when an unrecognized message type is received.

<br>

**Syntax:**

> ```gml
> elements_crossfire_events_on_unknown_callback(_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call for unknown message types.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# elements_crossfire_events_on_phase_changed_callback

This function sets the callback invoked whenever the client's internal CF_PHASE changes.

<br>

**Syntax:**

> ```gml
> elements_crossfire_events_on_phase_changed_callback(_callback)
> ```

|Argument|Type|Description|
|----|----|----|
|_callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call when the connection phase is updated.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

<br>