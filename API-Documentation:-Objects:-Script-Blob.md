# Script Blob

[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    script_blob

### Associated _Capabilities_

    read_script_tag
    write_script_tag

### Object Description

A **Script Blob** is a Javascript snippet that you can load into the pages of a store. When a customer visits the store's website, this Javascript is included in the web browser, augmenting the customer's shopping experience with your Javascript.

A script blob has one main attribute, `content` &mdash; The content of the script source to be loaded on the store's website. The `content` will be included inside a `<script>` element on the merchant's page. It is restricted to 1024 characters; if you need more space, you should use the [Script Tag](http://github.com/lexity/platform/wiki/API-Documentation:-Objects:-Script-Tag) object to load an externally-hosted script.

You should not use the `document.write()` function or add an `onload` listener in your script blobs, for the reasons given in the [Script Tag Documentation](http://github.com/lexity/platform/wiki/API-Documentation:-Objects:-Script-Tag).

If the store uninstalls your app, all of the script blobs which have been added to the store via your app will be removed.

### Object Attributes

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>id</code></td>
  <td>The unique id for this script blob.</td>
  <td></td>
</tr>
<tr>
  <td><code>content</code></td>
  <td>The content of a <code>&lt;script&gt;</code> element to be included on the store's website.</td>
  <td>Limited to 1024 characters; should be valid Javsascript which gracefully degrades in every web browser.</td>
</tr>
<tr>
  <td><code>created_at</code></td>
  <td>The time at which this script blob was created.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>updated_at</code></td>
  <td>The time at which this script blob was last updated.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
</tbody></table>

### Query Parameters Available for this Object:
<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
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

## Get script blobs

Request

<pre>GET {base_url}/script_blobs.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "script_blobs": [
    {
      "id": 123456,
      "content": "(function(){ console.log('I am an example script blob.'); }());",
      "created_at": "2011-01-01T00:00:01-08:00",
      "updated_at": "2011-01-01T00:00:01-08:00"
    }
  ]
}
</pre>

## Create a new script blob

Request

<pre>POST {base_url}/script_blobs.json</pre>

Request data

<pre>
{
  "script_blob": {
    "content": "(function(){ console.log('I am an example script blob.'); }());"
  }
}
</pre>

Example response

<pre>HTTP/1.1 201 Created

{
  "script_blob": {
    "id": 123456,
    "content": "(function(){ console.log('I am an example script blob.'); }());",
    "created_at": "2011-01-01T00:00:01-08:00",
    "updated_at": "2011-01-01T00:00:01-08:00"
  }
}
</pre>

## Count script blobs

Request

<pre>GET {base_url}/script_blobs/count.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "count": 2
}
</pre>

## Edit a script blob

Request

<pre>PUT {base_url}/script_blobs/{id}.json</pre>

Request data

<pre>
{
  "script_blob": {
    "content": "(function(){ console.log('I am a different script blob content'); }());"
  }
}
</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "script_blob": {
    "id": 123456,
    "content": "(function(){ console.log('I am a different script blob content'); }());",
    "created_at": "2011-01-01T00:00:01-08:00",
    "updated_at": "2012-01-01T00:00:01-08:00"
  }
}
</pre>

## Delete a script blob

Request

<pre>DELETE {base_url}/script_blobs/{id}.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{}

</pre>
