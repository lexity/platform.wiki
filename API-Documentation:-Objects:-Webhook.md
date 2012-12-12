(In progress)

[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    Webhook

### Associated _Capabilities_

    {none}

### Object Description

A **Webhook** is a request by a third-party app to be notified of events in the stores their apps are serving.

Right now, the only supported event is app uninstallation.

Webhooks can be created, viewed, updated and deleted through a REST API similar to that used by Script Tags and Blobs.  Each webhook created must include a publicly-visible url to which a POST request should be sent upon the event occurring.

### Object Attributes

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>id</code></td>
  <td>The unique id for this webhook.</td>
  <td></td>
</tr>
<tr>
  <td><code>format</code></td>
  <td>The format for the webhook POST body data.</td>
  <td>Currently, only <code>'json'</code>.</td>
</tr>
<tr>
  <td><code>topic</code></td>
  <td>The name of the event on which this webhook should be fired.</td>
  <td>Currently, only <code>'app/uninstalled'</code>.</td>
</tr>
<tr>
  <td><code>address</code></td>
  <td>The url that should be posted to when the event occurs.</td>
  <td></td>
</tr>
<tr>
  <td><code>created_at</code></td>
  <td>The date that the image was created.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>updated_at</code></td>
  <td>The date the image was last updated.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
</tbody></table>

### Receiving Fired Webhooks

When the requested event occurs, a POST request is sent to the url given in the webhook. The body of this request is specific to the topic of the webhook; `{}` for `app/uninstalled`.  The request also has several special headers set:

`x-lexity-topic`: The topic of the webhook.<br></br>
`x-lexity-store-id`: The lexity store id of the store with your app installed for which this webhook is being fired.<br></br>
`x-lexity-timestamp`: The timestamp in microseconds of when the event occurred.  (*Not* of when the webhook was sent).<br></br>
`x-lexity-hmac`: A base-64 encoded string for verification of the message.<br></br>

Note that webhooks will be sent soon after the event occurs, but not immediately, and so the timestamp may be a few minutes old already when you receive it.

In this version of the API, webhooks are only fired once; if the machine that you have listening for webhooks goes down it would be prudent to poll your stores to see if anything has changed.

### Verifying webhooks

We use your app's `app_secret` to authenticate our webhook messages. TODO TODO TODO

### Query Parameters Available for this Object:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>format</code></td>
  <td>Only show webhooks with <code>format</code> equal to this value.</td>
  <td></td>
</tr>
<tr>
  <td><code>address</code></td>
  <td>Only show webhooks with <code>address</code> equal to this value.</td>
  <td></td>
</tr>
<tr>
  <td><code>topic</code></td>
  <td>Only show webhooks with <code>topic</code> equal to this value.</td>
  <td></td>
</tr>
<tr>
  <td><code>limit</code></td>
  <td>Limit of number of objects in the response.</td>
  <td>Defaults to <code>50</code>, maximum allowed value is <code>250</code>.</td>
</tr>
<tr>
  <td><code>page</code></td>
  <td>For paginated responses, the page to show.</td>
  <td>Defaults to <code>1</code>.</td>
</tr>
<tr>
  <td><code>fields</code></td>
  <td>Comma-separated string with the fields to be returned in the response body.</td>
  <td>Returns all fields by default.</td>
</tr>
</tbody></table>

***

# Available API Interactions

## Get all webhooks for a store

Request

<pre>GET {base_url}/webhooks.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
    "webhooks": [{
        "created_at": "2012-12-08T02:14:56Z",
        "updated_at": "2012-12-08T02:14:56Z",
        "id": 56,
        "format": "json",
        "address": "//example.com/uninstalled",
        "topic": "app/uninstalled"
    }, {
        "created_at": "2012-12-09T01:09:12Z",
        "updated_at": "2012-12-10T03:54:33Z",
        "id": 57,
        "format": "json",
        "address": "//other.example.com/uninstalled",
        "topic": "app/uninstsalled"
    }]
}
</pre>

## Create a new webhook

Request

<pre>POST {base_url}/webhooks.json</pre>

Request data

<pre>
{
    "webhook": {
        "format": "json",
        "src": "//yetanother.example.com/uninstalled",
        "event": "app/uninstalled"
    }
}
</pre>

Example response

<pre>HTTP/1.1 201 Created

{
    "webhook": {
        "created_at": "2012-12-12T20:02:39Z",
        "updated_at": "2012-12-12T20:02:39Z",
        "id": 58,
        "format": "json",
        "address": "//yetanother.example.com/uninstalled",
        "topic": "app/uninstalled"
    }
}
</pre>

## Count webhooks

Request

<pre>GET {base_url}/webhooks/count.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "count": 3
}
</pre>

## Edit a webhook

Request

<pre>PUT {base_url}/webhooks/{id}.json</pre>

Request data

<pre>
{
  "webhook": {
    "src": "//yet.another.example.com/uninstalled"
  }
}
</pre>

Example response

<pre>HTTP/1.1 200 OK

{
    "webhook": {
        "created_at": "2012-12-12T20:02:39Z",
        "updated_at": "2012-12-12T20:02:39Z",
        "id": 58,
        "format": "json",
        "address": "//other.example.com/uninstalled",
        "topic": "app/uninstalled"
    }
}
</pre>

## Delete a webhook

Request

<pre>DELETE {base_url}/webhooks/{id}.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{}
</pre>