# WSocket
```ts
const wsocket = new WSocket(url: string | URL, protocols?: string | string[])
```
Or if instance is already created can use this
```ts
const wsocket = WSocket.get(url: string | URL)
```

# Warning
**URL is unqiue value**
Example
```ts
const wsocket1 = new WSocket("ws://example.com/")
const wsocket2 = new WSocket("ws://example.com/")
console.log(wsocket1 == wsocket2) // true
```
If you want to create 2 connections to same url randomize url
```ts
const wsocket1 = new WSocket("ws://example.com/?rndv=5")
const wsocket2 = new WSocket("ws://example.com/?rndv=5313")
console.log(wsocket1 == wsocket2) // false
```