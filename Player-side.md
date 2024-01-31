# Player connection protocol

The player's connection protocol is as follows. 
- First, the player connects via websocket to the player_ws_port address.
- In order to authenticate, he must send a websocket message of the form:
  ```
  {type:"connection", id:your_id, set_heartbeat:true or false}
  ```
  ```your_id```contains the id of the player. You can choose every string you wan. I advise the use of UUID.

  ```enable_ping_pong```will be true if you cannot handle disconnections.

  In that case, the middleware will send you ```{type:ping}``` message every 5 seconds, and you will have to respond ```{type:pong}```. If you don't do that, the connection will be cancelled.

> [!TIP]
> Enable heartbeat when you cannot handle correctly disconnections of the player

- The player is now connected and will appear in orange the monitor webpage section Players. Please see 'Monitor webpage' to understand the color given.

# Messages reception

When the player is connected, it would receive 2 types of messages:
- JSON State. It is a JSON of the following form: 