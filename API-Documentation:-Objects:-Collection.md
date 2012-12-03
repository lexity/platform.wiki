[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    custom_collection

### Associated _Capabilities_

    read_products

### Object Description

A **Custom Collection** is a collection of products chosen by the merchant.  It often, but not always, represents a category of good sold by the merchant, such as "jeans", "electronics", or "bath products".

The Lexity implementation of this API is intended to be familiar to Shopify developers, and so the fields that a product may contain are the same as those currently offered by the Shopify API.  Because we do not store all of the data that Shopify does, some of these fields may be null.  The provided fields are:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>body_html</code></td>
  <td>The displayable description of the collection.</td>
  <td></td>
</tr>
<tr>
  <td><code>handle</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported. </td>
</tr>
<tr>
  <td><code>id</code></td>
  <td>The platform-specific unique product id, as a string.</td>
  <td></td>
</tr>
<tr>
  <td><code>published_at</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported. </td>
</tr>
<tr>
  <td><code>sort_order</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported. </td>
</tr>
<tr>
  <td><code>template_suffix</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported. </td>
</tr>
<tr>
  <td><code>title</code></td>
  <td>The name of the collection.</td>
  <td></td>
</tr>
<tr>
  <td><code>updated_at</code></td>
  <td>The date the collection was last updated.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>image</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported. </td>
</tr>
</tbody></table>

Support for these fields may vary among the different platforms we support.

### Query Parameters Available for this Object:
<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>product_id</code></td>
  <td>Show all collections containing the product with the given product_id.</td>
  <td></td>
</tr>
<tr>
  <td><code>title</code></td>
  <td>Show all collections with the given title.</td>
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
  <td><code>since_id</code></td>
  <td>Only show objects with <code>product_id</code> greater than this value.</td>
  <td>Works by string comparison, even if the strings hold integers.</td>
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
  <td>Comma-separated string with the fields you want returned in the response body.</td>
  <td>Returns all fields by default.</td>
</tr>
</tbody></table>

***

# Available API Interactions

## Get all collections

Request

<pre>GET {base_url}/custom_collections.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK


{
    "custom_collections": [{
        "updated_at": "2010-05-14T02:02:36Z",
        "sort_order": null,
        "title": "Frontpage",
        "body_html": "",
        "id": "1602302",
        "template_suffix": null,
        "handle": null,
        "published_at": null
    }, {
        "updated_at": "2010-05-14T02:02:36Z",
        "sort_order": null,
        "title": "Free Shipping",
        "body_html": "",
        "id": "1805462",
        "template_suffix": null,
        "handle": null,
        "published_at": null
    }]
}


</pre>

## Get a collection by id

Request

<pre>GET {base_url}/custom_collections/{collection_id}.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
    "custom_collection": {
        "updated_at": "2010-05-14T02:02:36Z",
        "sort_order": null,
        "title": "Frontpage",
        "body_html": "",
        "id": "1602302",
        "template_suffix": null,
        "handle": null,
        "published_at": null
    }
}

</pre>

## Count products

Request

<pre>GET {base_url}/products/count.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "count": 2
}

</pre>