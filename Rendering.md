Stuck on my original line of thought for rendering the template. I initially thought that you would be able to send the template with the msg over websocket. In fact though, Vue doesn't support dynamic creation of templates as far as I can work out.

So the alternative is to pre-build the web page and use Express to deliver the whole thing. I am guessing the way to do that is buried in the Node-RED template node but I've not explored that yet.

It does mean that the Vue node can't be quite as flexible as I'd hoped since you would have to reload the page to get an updated template so it won't be feasible to dynamically update the template from a received msg.