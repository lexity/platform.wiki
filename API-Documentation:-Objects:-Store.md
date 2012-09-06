# Store

[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

Object name: **_store_**

Available query parameters:
<table><tr><td><code>fields</code></td><td>Comma-separated string with the sub-selected fields you want in the response body. Default <code>null</code> indicates you want all fields returned</td></tr></table>

## Get store info

### Request
<pre>GET {base_url}/store.json</pre>
### Request data
(empty)
### Example response
<pre>HTTP/1.1 200 OK

{
  "shop": {
    "domain": "examplestore.com",
    "email": "contact@examplestore.com",
    "pid": "a123b456",
    "store_url": "http://examplestore.com",
    "name": "Example Store",
    "phone": null,
    "store_owner": "John Smith",
  }
}
</pre>