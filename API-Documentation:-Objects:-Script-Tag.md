# Script Tag

[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    script_tag

### Associated _Capabilities_

    read_script_tag
    write_script_tag

### Object Description

A **Script Tag** is a Javascript URL that you can load into the pages of a store. When a customer visits the store's website, this Javascript is included in the web browser, augmenting the customer's shopping experience with your Javascript.

A script tag object revolves around the two main attributes `src` and `event`:

* `src` &mdash; The URL of the hosted script source to be included on the store's website.

* `event` &mdash; The DOM event that, when fired, triggers loading of a Script Tag with a `src` attribute set. The only allowable value at this point is `onload` (i.e. when the page is loaded).

_A note on the `src` attribute:_

We highly recommend that your script be available both to http and https requests at the same URL. If this is the case, then you can set the script source to the protocol-agnostic form that looks like `//my_cdn.com/my_script.js`.

When Lexity includes your script while a customer is browsing a site via http, it will not include any  Javascript files hosted on https servers (and vice-versa) for security reasons.

You should not use `document.write()` in your scripts - this function will be ignored by many browsers when it is called from an asynchronously loaded script.

You should not listen for the page load in your scripts - we already refrain from running your script until the page load event has fired, so code listening for onload will never be run.

If the store uninstalls your app, all of the script tags which have been added to the store via your app will be removed.

### Object Attributes

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>id</code></td>
  <td>The unique id for this script tag.</td>
  <td></td>
</tr>
<tr>
  <td><code>src</code></td>
  <td>The script source URL to be included on the store's website.</td>
  <td>Scripts starting with <code>http://</code> (<code>https://</code>) will only be included if the customer is browsing the site over http (https). Scripts starting with the protocol-agnostic <code>//</code> will be included with either protocol.</td>
</tr>
<tr>
  <td><code>event</code></td>
  <td>The trigger for this script tag to be loaded.</td>
  <td>Only <code>onload</code> is supported right now.</td>
</tr>
<tr>
  <td><code>created_at</code></td>
  <td>The time at which this script was created.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>updated_at</code></td>
  <td>The time at which this script was last updated.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
</tbody></table>

### Query Parameters Available for this Object:
<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>src</code></td>
  <td>Return object(s) with the given <code>src</code> (or an empty list).</td>
  <td>Filters via exact match.</td>
</tr>
<tr>
  <td><code>limit</code></td>
  <td>Limit of number of script tags in the response.</td>
  <td>Defaults to <code>50</code>, maximum allowed value is <code>250</code>.</td>
</tr>
<tr>
  <td><code>page</code></td>
  <td>For paginated responses, the page to show.</td>
  <td>Defaults to <code>1</code>.</td>
</tr>
<tr>
  <td><code>since_id</code></td>
  <td>Only show objects with id greater than this value.</td>
  <td></td>
</tr>
<tr>
  <td><code>created_at_min</code></td>
  <td>Show objects created after this date.</td>
  <td>Format: <code>YYYY-MM-DD</code></td>
</tr>
<tr>
  <td><code>created_at_max</code></td>
  <td>Show objects created before this date.</td>
  <td>Format: <code>YYYY-MM-DD</code></td>
</tr>
<tr>
  <td><code>updated_at_min</code></td>
  <td>Show objects updated after this date.</td>
  <td>Format: <code>YYYY-MM-DD</code></td>
</tr>
<tr>
  <td><code>updated_at_max</code></td>
  <td>Show objects updated before this date.</td>
  <td>Format: <code>YYYY-MM-DD</code></td>
</tr>
<tr>
  <td><code>fields</code></td>
  <td>Comma-separated string with the fields you want to returned in the response body.</td>
  <td>Defaults to <code>null</code>, indicating you want all fields to be returned</td>
</tr>
</tbody></table>

***

# Available API Interactions

## Get script tags

Request

<pre>GET {base_url}/script_tags.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "script_tags": [
    {
      "id": 123456,
      "src": "//my_cdn.com/my_script.js",
      "event": "onload",
      "created_at": "2011-01-01T00:00:01-08:00",
      "updated_at": "2011-01-01T00:00:01-08:00"
    }
  ]
}
</pre>

## Create a new script tag

Request

<pre>POST {base_url}/script_tags.json</pre>

Request data

<pre>
{
  "script_tag": {
    "src": "//my_cdn.com/my_script.js",
    "event": "onload"
  }
}
</pre>

Example response

<pre>HTTP/1.1 201 Created

{
  "script_tag": {
    "id": 123456,
    "src": "//my_cdn.com/my_script.js",
    "event": "onload",
    "created_at": "2011-01-01T00:00:01-08:00",
    "updated_at": "2011-01-01T00:00:01-08:00"
  }
}
</pre>

## Count script tags

Request

<pre>GET {base_url}/script_tags/count.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "count": 2
}
</pre>

## Edit a script tag

Request

<pre>PUT {base_url}/script_tags/{id}.json</pre>

Request data

<pre>
{
  "script_tag": {
    "src": "//my_cdn.com/my_other_script.js"
  }
}
</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "script_tag": {
    "id": 123456,
    "src": "//my_cdn.com/my_other_script.js",
    "event": "onload",
    "created_at": "2011-01-01T00:00:01-08:00",
    "updated_at": "2012-01-01T00:00:01-08:00"
  }
}
</pre>

## Delete a script tag

Request

<pre>DELETE {base_url}/script_tags/{id}.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{}
</pre>