# Examples

Swiftlet comes with ready-made Grasshopper definitions that show its components at work. They live in the [`Examples`](https://github.com/enmerk4r/Swiftlet/tree/main/Examples) folder of the repository.

- **`.gh` files** are for Grasshopper 1 (Rhino 8 and 9).
- **`.ghz` files** are for Grasshopper 2 (Rhino 9). Each one sits next to the `.gh` file it was made from.

Install Swiftlet 0.4.0 or later before opening a `.ghz` file. See [Grasshopper 2](Grasshopper-2) for what differs between the two versions.

## How far each Grasshopper 2 example was checked

Every Grasshopper 2 file was opened in Rhino 9 with Swiftlet 0.4.0 and left to solve. The status column says how far it got:

| Status | Meaning |
|---|---|
| **Results checked** | The file solves without errors, and its results were compared with the Grasshopper 1 file or checked against a live test (a real request, client or server). |
| **Runs** | The file opens and solves, but its results depend on something we could not use for the check, such as your own API key or a local server you start yourself. |

Examples that call public web services (httpbin.org, timeapi.io) depend on those services being up. If one is down or busy, the request component reports an error status, not a crash.

The screenshots of examples that contact a web service, OpenAI or a local server show the definition before it runs, so their result panels are empty. Examples that work offline, and the three timeapi.io requests, are shown with their results.

## Overview

| Example | Grasshopper 1 | Grasshopper 2 | What you need | Grasshopper 2 status |
|---|---|---|---|---|
| [Swiftlet sampler](#swiftlet-sampler) | [.gh][ffr-gh] | [.ghz][ffr-ghz] | Internet access | Results checked |
| [GET request](#get-request) | [.gh][get-simple-gh] | [.ghz][get-simple-ghz] | Internet access | Results checked |
| [GET with headers](#get-with-headers) | [.gh][get-headers-gh] | [.ghz][get-headers-ghz] | Internet access | Results checked |
| [GET with query parameters](#get-with-query-parameters) | [.gh][get-query-gh] | [.ghz][get-query-ghz] | Internet access | Results checked |
| [POST request](#post-request) | [.gh][post-gh] | [.ghz][post-ghz] | Internet access | Results checked |
| [Authentication headers](#authentication-headers) | [.gh][auth-gh] | [.ghz][auth-ghz] | Nothing | Results checked |
| [Multipart form data](#multipart-form-data) | [.gh][multipart-gh] | [.ghz][multipart-ghz] | Python 3 for the test receiver | Results checked |
| [Reading HTML](#reading-html) | [.gh][html-gh] | [.ghz][html-ghz] | Nothing | Results checked |
| [JSON casting](#json-casting) | [.gh][json-casting-gh] | [.ghz][json-casting-ghz] | Nothing | Results checked |
| [Building JSON](#building-json) | [.gh][json-construct-gh] | [.ghz][json-construct-ghz] | Nothing | Results checked |
| [Reading JSON](#reading-json) | [.gh][json-simple-gh] | [.ghz][json-simple-ghz] | Nothing | Results checked |
| [Reading nested JSON](#reading-nested-json) | [.gh][json-complex-gh] | [.ghz][json-complex-ghz] | Nothing | Results checked |
| [HTTP listener](#http-listener) | [.gh][listener-gh] | [.ghz][listener-ghz] | A way to send a request (browser, curl) | Results checked |
| [WebSocket](#websocket) | [Socket Listener .gh][socket-gh] | [Loopback .ghz][websocket-ghz] | Nothing | Results checked |
| [HTTP geometry server](#http-geometry-server) | [.gh][server-gh] | [.ghz][server-ghz] | Python 3 to send the test requests | Results checked |
| [MCP server for Rhino](#mcp-server-for-rhino) | [.gh][mcp-gh] | [.ghz][mcp-ghz] | An MCP client (for example Claude Desktop) | Results checked |
| [ChatGPT](#chatgpt) | [.gh][chatgpt-gh] | [.ghz][chatgpt-ghz] | An OpenAI API key | Runs |
| [Iris prediction](#iris-prediction) | [.gh][iris-simple-gh] | [.ghz][iris-simple-ghz] | Python with PyTorch and Flask | Results checked |
| [Iris prediction in 3D](#iris-prediction-in-3d) | [.gh][iris-3d-gh] | [.ghz][iris-3d-ghz] | Python with PyTorch and Flask | Results checked |
| [Image generation](#image-generation) | [DALL-E .gh][dalle-gh] | [.ghz][dalle-ghz] | Python 3 for the local test server; an OpenAI API key for real images | Results checked with a local test server; not checked with OpenAI |
| [Routes and transit stops](#routes-and-transit-stops) | [Google Maps .gh][maps-gh] | [.ghz][maps-ghz] | Python 3 for the local test server; Google and Transitland API keys for real data | Results checked with a local test server; not checked with Google or Transitland |

---

## Swiftlet sampler

One large definition that walks through most of Swiftlet: GET, POST, PATCH, PUT and DELETE requests, headers, query parameters and request bodies, the three authentication helpers, and building, reading and formatting JSON. The requests go to [httpbin.org](https://httpbin.org), a free service that echoes back what it receives, so each response panel shows exactly what Swiftlet sent.

**Expected result:** every status panel shows `200` and every response panel shows httpbin's echo of the request.

**Checked:** all request results match the Grasshopper 1 file, apart from values that change on every request.

In the Grasshopper 2 file every request component is saved disabled, with a red **ENABLE ME!** under it, so opening the file sends nothing. Enable the requests you want to try. httpbin.org accepts about two requests per second, so enabling all of them at once can bring back status `429` ("Too Many Requests") for some; recompute that component to send it again.

![Swiftlet sampler in Grasshopper 2](examples/gh2/swiftlet_examples.png)

## GET request

The smallest possible example: one GET request and a panel with the formatted JSON response.

It asks [timeapi.io](https://timeapi.io) for the current UTC time.

**Expected result:** status `200`, and a JSON object with one `utc_time` value.

**Checked:** in Grasshopper 1 and 2.

![GET request in Grasshopper 2](examples/gh2/get-simple.png)

## GET with headers

Adds a custom HTTP header to a GET request. httpbin.org echoes the request back, so you can see the header arrive.

**Expected result:** status `200`, and the response lists the `Timezone` header you sent.

![GET with headers in Grasshopper 2](examples/gh2/get-headers.png)

## GET with query parameters

Asks [timeapi.io](https://timeapi.io) for the current time in a time zone, passed as a query parameter.

**Expected result:** status `200` and the current date and time in Amsterdam.

![GET with query parameters in Grasshopper 2](examples/gh2/get-query-params.png)

## POST request

Sends a JSON body with a POST request to convert a date and time between two time zones.

**Expected result:** status `200` and a response containing the converted time (17:45 in Amsterdam is 09:45 in Los Angeles).

![POST request in Grasshopper 2](examples/gh2/post-simple.png)

## Authentication headers

Builds the three common kinds of authentication: an API key (as a header or a query parameter), Basic authentication, and a Bearer token. Nothing is sent; the panels show the headers you would attach to a request.

**Expected result:** panels such as `HEADER [ Authorization | Basic YWRtaW46PFBBU1NXT1JEPg== ]`.

![Authentication headers in Grasshopper 2](examples/gh2/auth.png)

## Multipart form data

Uploads a text field and a small file in one multipart request, the way a web form does. The Grasshopper 2 file was rebuilt with the current multipart components; the Grasshopper 1 file uses older components that are no longer available.

To try it, run the small receiver next to the file (`python multipart_receiver.py`), then enable the POST Request component. Step-by-step instructions and the expected values are in [multipart-gh2.md][multipart-howto].

**Expected result:** status `200`, and the receiver's reply lists the `title` field and the uploaded `origami.txt`.

![Multipart form data in Grasshopper 2](examples/gh2/multipart-form-data.png)

## Reading HTML

Parses small HTML documents and finds elements by tag, ID, class, attribute value and XPath, then reads their text and attributes.

**Expected result:** the panels on the right show the matching elements and their text, for example `Thomas Anderson` and `(917) 123-4567`.

![Reading HTML in Grasshopper 2](examples/gh2/html-parsing-simple.png)

## JSON casting

Shows that one piece of JSON text can be read as an array, an object or a single value, depending on what it contains.

![JSON casting in Grasshopper 2](examples/gh2/json-casting.png)

## Building JSON

Builds a JSON object from Grasshopper data: numbers, text, true/false values and a polyline stored as nested arrays.

![Building JSON in Grasshopper 2](examples/gh2/json-construct.png)

## Reading JSON

Reads a text, a number and a true/false value out of a small JSON object.

![Reading JSON in Grasshopper 2](examples/gh2/json-parsing-simple.png)

## Reading nested JSON

Reads a nested JSON document with numbers, true/false values, arrays and a polyline stored as nested arrays, and sorts its values by type.

![Reading nested JSON in Grasshopper 2](examples/gh2/json-parsing-complex.png)

## HTTP listener

Turns Grasshopper into a small web endpoint. The HTTP Listener waits on port `1917` at the route `/grasshopper`, shows each incoming request, and answers with a fixed JSON reply.

To try it, send a request while the file is open, for example:

```
curl -X POST http://localhost:1917/grasshopper -d "{\"msg\":\"hello\"}"
```

**Expected result:** the reply is `{"received": true, "err": null}`, and the panels show the method (`POST`) and the body you sent. A request to any other route gets `404`.

![HTTP listener in Grasshopper 2](examples/gh2/swiftlet-http-listener.png)

## WebSocket

Grasshopper 1 has a Socket Listener example that subscribes to a public data stream. That component is not available in Grasshopper 2, so the Grasshopper 2 file is a new, self-contained example: a local WebSocket server and a client on the same canvas send a message to each other. No external service is needed.

Everything is saved switched off. Follow the steps on the canvas or in [websocket-gh2.md][websocket-howto].

**Expected result:** the server receives `hello from Swiftlet` and the client receives `subscribed: origami`.

![WebSocket loopback in Grasshopper 2](examples/gh2/swiftlet-websocket-loopback.png)

## HTTP geometry server

Grasshopper as a geometry service: two routes take a JSON request, generate Voronoi cells, and answer with their total volume or area. The server is saved switched off; enable **Start server**, then send requests with the included `server_request.py`. Details in [server-gh2.md][server-howto].

The Grasshopper 2 file uses the native Populate Box and Voronoi 3D components, which produce different points and mesh cells than Grasshopper 1's, so the numbers will not match the Grasshopper 1 file.

**Expected result:** each request returns status `200` with a positive `volume` or `area`.

![HTTP geometry server in Grasshopper 2](examples/gh2/server_demo.png)

## MCP server for Rhino

Turns Rhino into a set of tools an AI assistant can use. The MCP Server listens on port `3001` and offers ten tools: create a sphere or box, move, rotate or scale an object, mesh a Brep, colour a mesh by its normals, list objects, and capture a viewport. See [MCP](MCP) for how to connect a client.

**Expected result:** a connected client lists the ten tools. Calling `create-sphere` adds a sphere to the Rhino document and returns its name; `list-objects` returns that name; `see-active-viewport` returns an image of the viewport.

**Checked:** with a test MCP client, using the calls above.

![MCP server in Grasshopper 2](examples/gh2/mcp-test.png)

## ChatGPT

Sends a question to OpenAI's chat completions API and reads the answer out of the JSON response.

Enter your own API key in the highlighted value at the top left before it can work; without one, OpenAI answers `401` and the answer panel stays empty. The file asks for the `gpt-6.1-sol` model; if OpenAI no longer offers it to your account, change the model name to a current one.

**Checked:** opens and solves without errors. Not checked against the live service, since that needs a key.

![ChatGPT in Grasshopper 2](examples/gh2/swiftlet-chat-gpt-example.png)

## Image generation

Shows how to turn an image returned by an image-generation API into something you can see in Rhino: the response's base64 text becomes PNG bytes, then a bitmap, then a coloured mesh.

The Grasshopper 1 file calls OpenAI's DALL-E, which OpenAI has since retired, and it relies on a Python script and an Import Image component that have no Grasshopper 2 equivalent. The Grasshopper 2 file is a new version built only from Swiftlet and standard Grasshopper 2 components, and it reads the response format that OpenAI's current image models use.

It comes set up to talk to a small **local test server** instead of OpenAI, so you can try it without an account or API key:

1. In the example folder, run `python image_fixture.py`.
2. Open the file and enable **Image request** (it is saved disabled, so opening the file sends nothing).
3. Disable it again when you're done, and stop the test server with Ctrl+C.

**Expected result (local test server):** status `200`, an image 2 pixels wide and 2 high, and a small mesh in Rhino coloured red and green on top, blue and white below (use Zoom Extents to find it). This is a fixed test pattern, not a generated picture.

**Checked:** against the local test server only. The request, the decoded image bytes, every pixel and the resulting mesh were checked. It has **not** been run against OpenAI. Using it with the real service means changing the address, adding your API key and choosing a current model; see [image-gh2.md][dalle-howto]. Real image generation can cost money, and a full-size image makes a very large mesh, so shrink it first.

![Image generation in Grasshopper 2](examples/gh2/swiftlet-dalle-example.png)

## Iris prediction

Calls a small machine-learning model from Grasshopper. The model is trained with PyTorch and served by a Python Flask server on your own machine; Grasshopper sends flower measurements and gets back a predicted species. Set up the server first by following the folder's [README][iris-readme].

**Expected result:** status `200` and a species name for each of the 150 samples in the panel on the right. Without the server running, the status shows `-1` and the result panels stay empty.

**Checked:** with the bundled model running locally. All 150 predictions matched a separate request to the same model with the same data.

![Iris prediction in Grasshopper 2](examples/gh2/iris-simple.png)

## Iris prediction in 3D

Sends all 150 samples of the Iris dataset to the same local model and shows the predictions in Rhino as a 3D scatter plot. Each point is one flower, placed by its sepal length, sepal width and petal length in centimetres, and coloured by the predicted species: blue for Iris Setosa, orange for Iris Versicolour, purple for Iris Virginica.

The Grasshopper 1 file draws a flower for each sample instead. That geometry did not carry over to Grasshopper 2, so the Grasshopper 2 file uses the simpler scatter plot; the request, the model and the predictions are the same.

The request component, **Predict Iris**, is saved disabled, so opening the file sends nothing. Start the server, then enable it. Step-by-step instructions are in [iris-gh2.md][iris-3d-howto].

**Expected result:** status `200`, 150 species names in the Predictions panel, and 150 coloured points in Rhino (use Zoom Extents to find them). The server rescales each batch it receives, so the predictions can change if you edit the samples.

**Checked:** with the bundled model running locally. All 150 predictions matched a separate request to the same model, and every point's position and colour was checked.

![Iris prediction in 3D in Grasshopper 2](examples/gh2/iris-3d.png)

## Routes and transit stops

Asks a directions service for a route between two places and a transit service for stops near a point, then draws the route as a polyline and the stops as points in Rhino.

The Grasshopper 1 file uses Google Maps directions, Transitland, a Python script and a separate plug-in, and draws the route over meshes of New York's boroughs. The Grasshopper 2 file is a new version built only from Swiftlet and standard Grasshopper 2 components. It uses Google's current Routes API, and you type the start, end and travel mode as JSON instead of picking points and a dropdown. It doesn't include the borough meshes or the map styling.

It comes set up to talk to a small **local test server** instead of Google and Transitland, so you can try it without accounts or API keys:

1. In the example folder, run `python maps_fixture.py`.
2. Open the file and enable **Route request** and **Stop request** (both are saved disabled, so opening the file sends nothing).
3. Disable them again when you're done, and stop the test server with Ctrl+C.

**Expected result (local test server):** two statuses of `200`, a polyline with five points, three stop points named `Fixture stop …`, a distance of 1200 metres and a duration of `240s`. These are made-up test values, not real directions. The geometry is drawn in longitude and latitude degrees near (-73.985, 40.754), so use Zoom Extents to find it; it is not to scale.

**Checked:** against the local test server only. Both requests, every route point, the three stops with their names, and the distance and duration were checked. It has **not** been run against Google or Transitland. Using it with the real services means changing the two addresses and adding your own API keys; see [maps-gh2.md][maps-howto]. Real services may return results this example doesn't handle yet, such as no stops or several pages of stops, and they can have usage limits and charges.

![Routes and transit stops in Grasshopper 2](examples/gh2/swiftlet-google-maps-api.png)

[ffr-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/food-for-rhino/swiftlet_examples.gh
[ffr-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/food-for-rhino/swiftlet_examples.ghz
[get-simple-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/get-simple.gh
[get-simple-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/get-simple.ghz
[get-headers-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/get-headers.gh
[get-headers-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/get-headers.ghz
[get-query-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/get-query-params.gh
[get-query-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/get-query-params.ghz
[post-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/post-simple.gh
[post-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/post-simple.ghz
[auth-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/auth.gh
[auth-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/auth.ghz
[multipart-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/multipart-form-data.gh
[multipart-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/multipart-form-data.ghz
[multipart-howto]: https://github.com/enmerk4r/Swiftlet/blob/main/Examples/swiftlet-simple-examples/multipart-gh2.md
[html-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/html-parsing-simple.gh
[html-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/html-parsing-simple.ghz
[json-casting-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/json-casting.gh
[json-casting-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/json-casting.ghz
[json-construct-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/json-construct.gh
[json-construct-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/json-construct.ghz
[json-simple-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/json-parsing-simple.gh
[json-simple-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/json-parsing-simple.ghz
[json-complex-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/json-parsing-complex.gh
[json-complex-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-simple-examples/json-parsing-complex.ghz
[listener-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-listeners/swiftlet-http-listener.gh
[listener-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-listeners/swiftlet-http-listener.ghz
[socket-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-listeners/swiftlet-socket-listener.gh
[websocket-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-listeners/swiftlet-websocket-loopback.ghz
[websocket-howto]: https://github.com/enmerk4r/Swiftlet/blob/main/Examples/swiftlet-listeners/websocket-gh2.md
[server-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-server-components/server_demo.gh
[server-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-server-components/server_demo.ghz
[server-howto]: https://github.com/enmerk4r/Swiftlet/blob/main/Examples/swiftlet-server-components/server-gh2.md
[mcp-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-mcp/mcp-test.gh
[mcp-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-mcp/mcp-test.ghz
[chatgpt-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-openai-api/swiftlet-chat-gpt-example.gh
[chatgpt-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-openai-api/swiftlet-chat-gpt-example.ghz
[dalle-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-openai-api/swiftlet-dalle-example.gh
[dalle-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-openai-api/swiftlet-dalle-example.ghz
[dalle-howto]: https://github.com/enmerk4r/Swiftlet/blob/main/Examples/swiftlet-openai-api/image-gh2.md
[iris-simple-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-iris-prediction/iris-simple.gh
[iris-simple-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-iris-prediction/iris-simple.ghz
[iris-3d-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-iris-prediction/iris-3d.gh
[iris-3d-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-iris-prediction/iris-3d.ghz
[iris-3d-howto]: https://github.com/enmerk4r/Swiftlet/blob/main/Examples/swiftlet-iris-prediction/iris-gh2.md
[iris-readme]: https://github.com/enmerk4r/Swiftlet/blob/main/Examples/swiftlet-iris-prediction/README.md
[maps-gh]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-google-maps-api/swiftlet-google-maps-api.gh
[maps-ghz]: https://github.com/enmerk4r/Swiftlet/raw/main/Examples/swiftlet-google-maps-api/swiftlet-google-maps-api.ghz
[maps-howto]: https://github.com/enmerk4r/Swiftlet/blob/main/Examples/swiftlet-google-maps-api/maps-gh2.md
