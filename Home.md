# SSE Hub

It's a Server-Sent Events Hub

## Overview

![](https://github.com/sohosai/sse-hub/wiki/images/overview.png)

## Installation

```bash
$ git clone https://github.com/sohosai/sse-hub.git
$ cd sse-hub
$ npm install
```

## Usage

### Start SSE Hub
```bash
$ npm start
```
It's running on port 3000.

Or you can use `PORT` environment variable to specify the listening port like below:
```
$ PORT=8124 npm start
```

### Subscribe the Stream

This code subscribes the stream named as `foo` and logs received `bar` events:
```javascript
var evtSource = new EventSource('http://sse-hub-host/api/streams/foo/events');
evtSource.addEventListener('bar', function (e) {
  console.log(e);
}, false);
```

### Publish some events to the stream

This commands publish events to the `foo` stream:
```bash
$ curl -d '{"event": "bar", "data": "blah-blah-blah"}' http://sse-hub-host/api/streams/foo/events
```