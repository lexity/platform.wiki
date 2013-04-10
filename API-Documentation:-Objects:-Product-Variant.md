[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    variant

### Associated _Capabilities_

    read_products

### Object Description

A **Product Variant** is an item for sale by the merchant, which is one of that merchant's products with an option, such as color or style, specified.  For more, see the description in the [Product documentation.](https://github.com/lexity/platform/wiki/API-Documentation:-Objects:-Product-(In-Progress))

Product variants are always attached to products, and so our API only permits querying for the variants of a particular product, not all variants offered by a store.

The Lexity implementation of this API is intended to be familiar to Shopify developers, and so the fields that a product may contain are the same as those currently offered by Shopify.  Because we do not store all of the data that Shopify does, some of these fields may be null.  The provided fields are:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>compare_at_price</code></td>
  <td>A price to compare the current price to.</td>
  <td>This could be the MSRP, or the regular price if the object is currently on sale, or something else. </td>
</tr>
<tr>
  <td><code>created_at</code></td>
  <td>The date this object was created.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>fulfillment_service</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported.       </td>
</tr>
<tr>
  <td><code>grams</code></td>
  <td>The item's weight in grams.</td>
  <td></td>
</tr>
<tr>
  <td><code>id</code></td>
  <td>A string containing the platform-specific unique product variant id.</td>
  <td></td>
</tr>
<tr>
  <td><code>inventory_management</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported.       </td>
</tr>
<tr>
  <td><code>inventory_policy</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported.       </td>
</tr>
<tr>
  <td><code>option1</code></td>
  <td>The choice of the first option for this variant.</td>
  <td>For example, 'green' or 'XXL'.                  </td>
</tr>
<tr>
  <td><code>option2</code></td>
  <td>The choice of the second option for this variant.</td>
  <td></td>
</tr>
<tr>
  <td><code>option3</code></td>
  <td>The choice of the third option for this variant.</td>
  <td></td>
</tr>
<tr>
  <td><code>position</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported.       </td>
</tr>
<tr>
  <td><code>price</code></td>
  <td>The price of this item.</td>
  <td></td>
</tr>
<tr>
  <td><code>product_id</code></td>
  <td>A string containing the platform-specific unique product id, for the product that this is a variant of.</td>
  <td></td>
</tr>
<tr>
  <td><code>requires_shipping</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported.       </td>
</tr>
<tr>
  <td><code>sku</code></td>
  <td>The SKU for this item.</td>
  <td>A string decided upon by the merchant - you cannot count on uniqueness between stores.</td>
</tr>
<tr>
  <td><code>taxable</code></td>
  <td> Always <code>null</code>.</td>
  <td> Not yet supported.       </td>
</tr>
<tr>
  <td><code>title</code></td>
  <td>The name of this variant.</td>
  <td></td>
</tr>
<tr>
  <td><code>updated_at</code></td>
  <td>The date that this variant was last updated.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>inventory_quantity</code></td>
  <td>The number of units of this item in stock.</td>
  <td></td>
</tr>
</tbody></table>

Support for these fields may vary among the different platforms we support.

### Query Parameters Available for this Object:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>since_id</code></td>
  <td>Only show variants with <code>id</code> greater than this value.</td>
  <td>Works by string comparison, even if the strings hold integers.</td>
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

## Get all variants for a product

Request

<pre>GET {base_url}/products/{product_id}/variants.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
    "variants": [{
        "taxable": null,
        "product_id": "11968542",
        "id": "30426592",
        "fulfillment_service": null,
        "inventory_quantity": 5,
        "price": "19.00",
        "grams": null,
        "updated_at": "2010-05-14T02:02:42Z",
        "sku": null,
        "inventory_policy": null,
        "compare_at_price": null,
        "created_at": "2010-05-14T02:02:42Z",
        "requires_shipping": null,
        "inventory_management": null,
        "option1": "Medium",
        "position": null,
        "option2": "",
        "option3": "",
        "title": "Medium"
    }]
}

</pre>

## Get a variant by id

Request

<pre>GET {base_url}/products/{product_id}/variants/{variant_id}.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
    "variant": {
        "taxable": null,
        "product_id": "11968542",
        "updated_at": "2010-05-14T02:02:42Z",
        "fulfillment_service": null,
        "title": "Medium",
        "price": "19.00",
        "inventory_management": null,
        "inventory_policy": null,
        "requires_shipping": null,
        "position": null,
        "grams": null,
        "option1": "Medium",
        "option2": "",
        "option3": "",
        "inventory_quantity": 5,
        "id": "30426592",
        "sku": null,
        "compare_at_price": null,
        "created_at": "2010-05-14T02:02:42Z"
    }
}

</pre>

## Count variants

Request

<pre>GET {base_url}/products/{product_id}/variants/count.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "count": 1
}

</pre>