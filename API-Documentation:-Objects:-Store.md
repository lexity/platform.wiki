# Store

[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    store

### Object Attributes

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>id</code></td>
  <td>Unique identifier of this store (its "public id" or "id")</td>
  <td>String; allowable characters <code>a-z</code>, <code>A-Z</code>, <code>0-9</code> and the period <code>.</code></td>
</tr>
<tr>
  <td><code>store_url</code></td>
  <td>URL for the store's homepage</td>
  <td></td>
</tr>
<tr>
  <td><code>email</code></td>
  <td>Email address for this store.</td>
  <td></td>
</tr>
<tr>
  <td><code>name</code></td>
  <td>Store's name</td>
  <td><i>(optional)</i></td>
</tr>
<tr>
  <td><code>owner_name</code></td>
  <td>Name of store owner</td>
  <td><i>(optional)</i></td>
</tr>
<tr>
  <td><code>phone</code></td>
  <td>Phone number associated with account</td>
  <td><i>(optional)</i></td>
</tr>
</tbody></table>

### Query Parameters Available for this Object:
<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>fields</code></td>
  <td>Comma-separated string with the fields you want to returned in the response body.
  <td>Defaults to <code>null</code>, indicating you want all fields to be returned</td>
</tr>
</tbody></table>

***

# Available API Interactions

## Get store info

Request

<pre>GET {base_url}.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "store": {
    "id": "a123b456",
    "store_url": "http://examplestore.com",
    "email": "contact@examplestore.com",
    "name": "Example Store",
    "owner_name": "John Smith",
    "phone": "1-111-111-1111",
  }
}
</pre>