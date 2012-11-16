# Script Tag

[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    product

### Associated _Capabilities_

    read_product

### Object Description

A **Product** is an item for sale by the merchant.  It is not necessarily purchaseable - for items with product **variants**, only the variants are purchaseable.  For example, an iPhone might be a product, with variants "white" and "black", and the customer must choose a variant to buy.

The Lexity implementation of this API is intended to be familiar to Shopify developers, and so the fields that a product may contain are the same as those currently offered by Shopify.  Because we do not store all of the data that Shopify does, some of these fields may be null.  The provided fields are:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>body_html</code></td>
  <td>The displayable description of the product.</td>
  <td></td>
<tr>
<tr>
  <td><code>created_at</code></td>
  <td>The date that the product was first added.</td>
  <td></td>
<tr>
<tr>
  <td><code>handle</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not supported.</td>
<tr>
<tr>
  <td><code>id</code></td>
  <td>A string holding the platform-specific unique product id.</td>
  <td></td>
<tr>
<tr>
  <td><code>product_type</code></td>
  <td>A string describing the general type of the product.</td>
  <td>Often but not always related to a collection that the product is in.</td>
<tr>
<tr>
  <td><code>published_at</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not supported.</td>
<tr>
<tr>
  <td><code>template_suffix</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not supported.</td>
<tr>
<tr>
  <td><code>title</code></td>
  <td>The name of the product</td>
  <td></td>
<tr>
<tr>
  <td><code>updated_at</code></td>
  <td>The date the product was last updated.</td>
  <td></td>
<tr>
<tr>
  <td><code>vendor</code></td>
  <td>The manufacturer of the product.</td>
  <td></td>
<tr>
<tr>
  <td><code>tags</code></td>
  <td>Zero or more product attributes, separated by commas.</td>
  <td></td>
<tr>
<tr>
  <td><code>variants</code></td>
  <td>An embedded list of all product variants for this product.</td>
  <td></td>
<tr>
<tr>
  <td><code>images</code></td>
  <td>An embedded list of all product images for this product.</td>
  <td></td>
<tr>
<tr>
  <td><code>options</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not supported.</td>
<tr>
</tbody></table>

### Query Parameters Available for this Object:
<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>product_id</code></td>
  <td>Return product(s) with the given <code>product_id</code> (or an empty list).</td>
  <td>Filters via exact match.</td>
</tr>
<tr>
  <td><code>store_id</code></td>
  <td>Return product(s) with the given <code>store_id</code> (or an empty list).</td>
  <td>Filters via exact match.</td>
</tr>
<tr>
  <td><code>vendor</code></td>
  <td>Return product(s) with the given <code>vendor</code> (or an empty list).</td>
  <td>Filters via exact match.</td>
</tr>
<tr>
  <td><code>type</code></td>
  <td>Return product(s) with the given <code>type</code> (or an empty list).</td>
  <td>Filters via exact match.</td>
</tr>
<tr>
  <td><code>category_id</code></td>
  <td>Return product(s) with the given <code>category_id</code> (or an empty list).</td>
  <td>Filters via exact match.</td>
</tr>
<tr>
  <td><code>limit</code></td>
  <td>Limit of number of prodcuts in the response.</td>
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
  <td>Comma-separated string with the fields you want returned in the response body.</td>
  <td>Defaults to <code>null</code>, indicating you want all fields to be returned.</td>
</tr>
</tbody></table>

***

# Available API Interactions

## Get all products

Request

<pre>GET {base_url}/products.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "products": [{
    "body_html": "",
    "tags": "Emotive, Flash Memory, MP3, Music",
    "vendor": "Apple",
    "title": "IPod Nano - 8GB",
    "product_type": "Cult Products",
    "created_at": "2012-10-16T11:31:17Z",
    "id": "632910392",
    "options": null,
    "published_at": null,
    "updated_at": "2012-10-16T11:31:17Z",
    "handle": null,
    "template_suffix": null,
    "variants": [{
      "price": "199.00",
      "compare_at_price": null,
      "grams": "200",
      "created_at": "2012-10-30T16:09:40Z",
      "position": null,
      "title": "Green",
      "option1": "Green",
      "id": "39072856",
      "option3": null,
      "option2": null,
      "updated_at": "2012-10-30T16:09:40Z",
      "taxable": null,
      "fulfillment_service": null,
      "requires_shipping": null,
      "product_id": "632910392",
      "inventory_quantity": 30,
      "sku": "IPOD2008GREEN",
      "inventory_management": null,
      "inventory_policy": null
    }],
    "images": [{
      "created_at": "2012-10-30T16:09:40Z",
      "position": 2,
      "id": "562641783",
      "updated_at": "2012-10-30T16:09:40Z",
      "product_id": "632910392",
      "src": "//my_cdn.com/ipod2.png"
    }, {
      "created_at": "2012-10-30T16:09:40Z",
      "position": 1,
      "id": "850703190",
      "updated_at": "2012-10-30T16:09:40Z",
      "product_id": "632910392",
      "src": "//my_cdn.com/ipod.png"
    }],
  }]
}
</pre>

## Get a product by id

Request

<pre>GET {base_url}/products/632910392.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "product":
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