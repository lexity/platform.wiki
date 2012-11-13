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
<tr># Script Tag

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

<tr>
  <td><code>options</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not supported.</td>
<tr>
</tbody></table>