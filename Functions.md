# on
Return store for the specified event name
```ts
const eventName = wsocket.on(eventName: string)
```

# emit
Local emit event by event name
```ts
wsocket.emit(eventName: string, ...args: unknown[])
```

# getState
Return readable store for websocket readyState
```ts
const state = wsocket.getState()
$: $state && onStateChange()

function onStateChange() {
  console.log("New state", $state)
}
```

# open
Open connection. If the connection was not closed (readyState !== WebSocket.CLOSE) then nothing will happen.
```ts
wsocket.open()
```

# close
Open connection. If the connection was not opened (readyState !== WebSocket.OPEN) then nothing will happen.
```ts
wsocket.close()
```

# send
Send data by event name. Send json {event: eventName, data: data}
```ts
wsocket.send(eventName: string, data: unknown)
```

# sendPlainText
Send string
```ts
wsocket.sendPlainText(text: string)
```
