[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    product

### Associated _Capabilities_

    read_product

### Object Description

A **Product** is an item for sale by the merchant.  It is not necessarily purchaseable - for items with product **variants**, only the variants are purchaseable.  For example, a t-shirt might be a product, with variants for each color and size, and the customer must choose a variant to buy.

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
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
<tr>
<tr>
  <td><code>handle</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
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
  <td>Not yet supported.</td>
<tr>
<tr>
  <td><code>template_suffix</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
<tr>
<tr>
  <td><code>title</code></td>
  <td>The name of the product</td>
  <td></td>
<tr>
<tr>
  <td><code>updated_at</code></td>
  <td>The date the product was last updated.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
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
  <td>See <a href="https://github.com/lexity/platform/wiki/API-Documentation:-Object:-Product-Variant-(In-Progress)">Product Variants</a>.</td>
<tr>
<tr>
  <td><code>images</code></td>
  <td>An embedded list of all product images for this product.</td>
  <td>See <a href="https://github.com/lexity/platform/wiki/API-Documentation:-Objects:-Product-Image-(In-Progress)">Product Images</a>.</td>
<tr>
<tr>
  <td><code>options</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
<tr>
</tbody></table>

Support for these fields may vary among the different platforms we support.

### Query Parameters Available for this Object:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>vendor</code></td>
  <td>Return product(s) with the given <code>vendor</code> (or an empty list).</td>
  <td>Filters via exact match.</td>
</tr>
<tr>
  <td><code>product_type</code></td>
  <td>Return product(s) with the given <code>product_type</code> (or an empty list).</td>
  <td>Filters via exact match.</td>
</tr>
<tr>
  <td><code>category_id</code></td>
  <td>Return product(s) contained in the category with the given <code>category_id</code> (or an empty list).</td>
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
  <td>Works by string comparison, even if the strings hold integers.</td>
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
    "body_html": "These top quality office bamboo pots allow you to liven up a dreary workspace with color and life.  Floral decorations and a high-quality glaze make the pot aesthetic as well as functional for bringing greenery into the office.  Just fill them with rocks or gravel and water once a month.",
    "tags": "Pottery, Bamboo, Office Decorations",
    "vendor": "Zen Pottery",
    "title": "Clay Bamboo Pot",
    "product_type": "Office Planters",
    "created_at": "2012-10-11T11:31:10Z",
    "id": "1c38f443",
    "options": null,
    "published_at": null,
    "updated_at": "2012-10-14T11:12:17Z",
    "handle": null,
    "template_suffix": null,
    "variants": [{
      "price": "40.00",
      "compare_at_price": null,
      "grams": "500",
      "created_at": "2012-10-11T11:31:10Z",
      "position": null,
      "title": "Green",
      "option1": "Green",
      "id": "b4730dd8",
      "option3": null,
      "option2": null,
      "updated_at": "2012-10-14T11:12:17Z",
      "taxable": null,
      "fulfillment_service": null,
      "requires_shipping": null,
      "product_id": "1c38f443",
      "inventory_quantity": 45,
      "sku": "BMBPLNTR2012GRN",
      "inventory_management": null,
      "inventory_policy": null
    }],
    "images": [{
      "created_at": "2012-10-11T11:31:10Z",
      "position": 2,
      "id": "ab23327f",
      "updated_at": "2012-10-14T11:12:17Z",
      "product_id": "1c38f443",
      "src": "//my_cdn.com/pot2.png"
    }, {
      "created_at": "2012-10-11T11:31:10Z",
      "position": 1,
      "id": "8fcd9302",
      "updated_at": "2012-10-14T11:12:17Z",
      "product_id": "1c38f443",
      "src": "//my_cdn.com/pot.png"
    }, {
    "body_html": "A bag of colorful rocks for placing in bamboo planters.",
    "tags": "Pottery, Bamboo, Office Decorations",
    "vendor": "Zen Pottery",
    "title": "Bamboo Pot Rocks",
    "product_type": "Office Planters",
    "created_at": "2012-10-11T11:33:38Z",
    "id": "3b123432",
    "options": null,
    "published_at": null,
    "updated_at": "2012-10-11T11:33:38Z",
    "handle": null,
    "template_suffix": null,
    "variants": [],
    "images": []
  }]
}
</pre>

## Get a product by id

Request

<pre>GET {base_url}/products/1c38f443.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "product": {
    "body_html": "These top quality office bamboo pots allow you to liven up a dreary workspace with color and life. Floral decorations and a high-quality glaze make the pot aesthetic as well as functional for bringing greenery into the office. Just fill them with rocks or gravel and water once a month.",
    "tags": "Pottery, Bamboo, Office Decorations",
    "vendor": "Zen Pottery",
    "title": "Clay Bamboo Pot",
    "product_type": "Office Planters",
    "created_at": "2012-10-11T11:31:10Z",
    "id": "1c38f443",
    "options": null,
    "published_at": null,
    "updated_at": "2012-10-14T11:12:17Z",
    "handle": null,
    "template_suffix": null,
    "variants": [{
      "price": "40.00",
      "compare_at_price": null,
      "grams": "500",
      "created_at": "2012-10-11T11:31:10Z",
      "position": null,
      "title": "Green",
      "option1": "Green",
      "id": "b4730dd8",
      "option3": null,
      "option2": null,
      "updated_at": "2012-10-14T11:12:17Z",
      "taxable": null,
      "fulfillment_service": null,
      "requires_shipping": null,
      "product_id": "1c38f443",
      "inventory_quantity": 45,
      "sku": "BMBPLNTR2012GRN",
      "inventory_management": null,
      "inventory_policy": null
    }],
    "images": [{
      "created_at": "2012-10-11T11:31:10Z",
      "position": 2,
      "id": "ab23327f",
      "updated_at": "2012-10-14T11:12:17Z",
      "product_id": "1c38f443",
      "src": "//my_cdn.com/pot2.png"
    }, {
      "created_at": "2012-10-11T11:31:10Z",
      "position": 1,
      "id": "8fcd9302",
      "updated_at": "2012-10-14T11:12:17Z",
      "product_id": "1c38f443",
      "src": "//my_cdn.com/pot.png"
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