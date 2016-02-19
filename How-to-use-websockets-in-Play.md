## How do I handle a request that returns a web socket?

### Client Side API
* Connection
  * Open
  * Close
* Send Data
  * send(message)
* Reception Callbacks
  * onOpen
  * onClosed
  * onMessage(message)
  * onError(error)

### Websockets in Play!

    using[A](f: (RequestHeader) ⇒ (Iteratee[A, _], Enumerator[A]))
    
    def index = WebSocket.using[String] { request =>
      val in = Iteratee.foreach[String](chunk => println(chunk))
      val out = Enumerator("Hello!")
      (in, out)
    }



## How do I test an end point that returns a web socket?

## Iteratees

[Understanding Play2 Iteratees for Normal Humans](http://mandubian.com/2012/08/27/understanding-play2-iteratees-for-normal-humans/)

## References
* http://www.slideshare.net/FabioTiriticco/websocket-wiith-scala-and-play-framework
***