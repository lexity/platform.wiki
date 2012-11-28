[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    collect

### Associated _Capabilities_

    read_products

### Object Description

A **Collect** is a product-collection pair.  It indicates that a certain product is in a collection.  It might be used, for example, to get the date when a product was added to a collection, although this functionality is not supported by Lexity at the moment.

The Lexity implementation of this API is intended to be familiar to Shopify developers, and so the fields that a product may contain are the same as those currently offered by the Shopify API.  Because we do not store all of the data that Shopify does, some of these fields may be null.  The provided fields are:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>collection_id</code></td>
  <td>A string holding the platform-specific unique collection id.</td>
  <td></td>
</tr>
<tr>
  <td><code>created_at</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>featured</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>id</code></td>
  <td>A string holding the platform-specific collect id.</td>
  <td></td>
</tr>
<tr>
  <td><code>position</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>product_id</code></td>
  <td>A string holding the platform-specific product id.</td>
  <td></td>
</tr>
<tr>
  <td><code>sort_value</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>updated_at</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
</tbody></table>

Support for these fields may vary among the different platforms we support.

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
  <td><code>fields</code></td>
  <td>Comma-separated string with the fields to be returned in the response body.</td>
  <td>Returns all fields by default.</td>
</tr>
</tbody></table>

***

# Available API Interactions

## Get all collects

Request

<pre>GET {base_url}/collects.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
    "collects": [{
        "product_id": "11969262",
        "updated_at": null,
        "featured": null,
        "sort_value": null,
        "position": null,
        "id": "1602302",
        "collection_id": "1602302",
        "created_at": null
    }, {
        "product_id": "11969252",
        "updated_at": null,
        "featured": null,
        "sort_value": null,
        "position": null,
        "id": "1602302",
        "collection_id": "1602302",
        "created_at": null
    }, {
        "product_id": "11968932",
        "updated_at": null,
        "featured": null,
        "sort_value": null,
        "position": null,
        "id": "1602302",
        "collection_id": "1602302",
        "created_at": null
    }, {
        "product_id": "11968602",
        "updated_at": null,
        "featured": null,
        "sort_value": null,
        "position": null,
        "id": "1602302",
        "collection_id": "1602302",
        "created_at": null
    }, {
        "product_id": "11968642",
        "updated_at": null,
        "featured": null,
        "sort_value": null,
        "position": null,
        "id": "1602302",
        "collection_id": "1602302",
        "created_at": null
    }]
}

</pre>

## Count collects

Request

<pre>GET {base_url}/collects/count.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "count": 5
}

</pre>