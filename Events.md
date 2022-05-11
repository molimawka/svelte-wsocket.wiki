# message
Trigger any incoming message. Return no parsed text
```ts
wsocket.on("message")
```

# open
Trigger after websocket connection is open
```ts
wsocket.on("open")
```

# close
Trigger after websocket connection is close. Return `{code: number, reason?: string}`
```ts
wsocket.on("close")
```

# error
Trigger is websocket is error. Return error event
```ts
wsocket.on("error")
```