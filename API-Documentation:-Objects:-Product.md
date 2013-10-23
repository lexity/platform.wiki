[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    product

### Associated _Capabilities_

    read_products

### Object Description

A **Product** is an item for sale by the merchant.  Products cannot be purchased - only **Product Variants** can be bought.  For example, an apparel seller has products for each t-shirt style. For a given t-shirt style, each size is its own product variant; the customer buys a particular size (variant) of a particular t-shirt (product).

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
  <td><code>url</code></td>
  <td>The url for the product page.</td>
  <td>Not guaranteed to be the canonical URL, for stores with many paths for the same product.</td>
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
        "updated_at": "2010-05-14T02:02:42Z",
        "title": "Vision-oriented exuding adapter",
        "body_html": "&lt;p&gt;So this is a product.&lt;/p&gt;\n&lt;p&gt;The text you see here is a Product Description. Every product has a price, a weight, a picture and a description.  To edit the description of this product or to create a new product you can go to the &lt;a href=\"/admin/products\"&gt;Products Tab&lt;/a&gt; of the administration menu.&lt;/p&gt;\n&lt;p&gt;Once you have mastered the creation and editing of products you will want your products to show up on your Shopify site.  There is a two step process to do this.&lt;/p&gt;\n&lt;p&gt;First you need to add your products to a Collection.  A Collection is an easy way to group products together. If you go to the &lt;a href=\"/admin/collections\"&gt;Collections Tab&lt;/a&gt; of the administration menu you can begin creating collections and adding products to them.&lt;/p&gt;\n&lt;p&gt;Second you&amp;#8217;ll need to create a link from your shop&amp;#8217;s navigation menu to your Collections. You can do this by going to the &lt;a href=\"/admin/links\"&gt;Navigations Tab&lt;/a&gt; of the administration menu and clicking on &amp;#8220;Add a link&amp;#8221;.&lt;/p&gt;\n&lt;p&gt;Good luck with your shop!&lt;/p&gt;",
        "vendor": "Shopify",
        "product_type": "Shirts",
        "images": [],
        "tags": "Demo, T-Shirt",
        "variants": [{
            "updated_at": "2010-05-14T02:02:42Z",
            "product_id": "11968542",
            "taxable": null,
            "title": "Medium",
            "fulfillment_service": null,
            "price": "19.00",
            "inventory_management": null,
            "inventory_policy": null,
            "requires_shipping": null,
            "grams": null,
            "position": null,
            "option3": "",
            "option2": "",
            "option1": "Medium",
            "id": "30426592",
            "inventory_quantity": 5,
            "created_at": "2010-05-14T02:02:42Z",
            "compare_at_price": null,
            "sku": null
        }],
        "options": null,
        "id": "11968542",
        "template_suffix": null,
        "handle": null,
        "created_at": "2010-05-14T02:02:42Z",
        "published_at": null
    }, {
        "updated_at": "2010-05-14T02:02:41Z",
        "title": "Optimized client-driven migration",
        "body_html": "&lt;p&gt;So this is a product.&lt;/p&gt;\n&lt;p&gt;The text you see here is a Product Description. Every product has a price, a weight, a picture and a description.  To edit the description of this product or to create a new product you can go to the &lt;a href=\"/admin/products\"&gt;Products Tab&lt;/a&gt; of the administration menu.&lt;/p&gt;\n&lt;p&gt;Once you have mastered the creation and editing of products you will want your products to show up on your Shopify site.  There is a two step process to do this.&lt;/p&gt;\n&lt;p&gt;First you need to add your products to a Collection.  A Collection is an easy way to group products together. If you go to the &lt;a href=\"/admin/collections\"&gt;Collections Tab&lt;/a&gt; of the administration menu you can begin creating collections and adding products to them.&lt;/p&gt;\n&lt;p&gt;Second you&amp;#8217;ll need to create a link from your shop&amp;#8217;s navigation menu to your Collections. You can do this by going to the &lt;a href=\"/admin/links\"&gt;Navigations Tab&lt;/a&gt; of the administration menu and clicking on &amp;#8220;Add a link&amp;#8221;.&lt;/p&gt;\n&lt;p&gt;Good luck with your shop!&lt;/p&gt;",
        "vendor": "Shopify",
        "product_type": "Shirts",
        "images": [],
        "tags": "Demo, T-Shirt",
        "variants": [{
            "updated_at": "2010-05-14T02:02:41Z",
            "product_id": "11968552",
            "taxable": null,
            "title": "Medium",
            "fulfillment_service": null,
            "price": "19.00",
            "inventory_management": null,
            "inventory_policy": null,
            "requires_shipping": null,
            "grams": null,
            "position": null,
            "option3": "",
            "option2": "",
            "option1": "Medium",
            "id": "30426602",
            "inventory_quantity": 5,
            "created_at": "2010-05-14T02:02:41Z",
            "compare_at_price": null,
            "sku": null
        }],
        "options": null,
        "id": "11968552",
        "template_suffix": null,
        "handle": null,
        "created_at": "2010-05-14T02:02:41Z",
        "published_at": null
    }, {
        "updated_at": "2010-05-14T02:02:42Z",
        "title": "Vision-oriented tertiary monitoring",
        "body_html": "&lt;p&gt;So this is a product.&lt;/p&gt;\n&lt;p&gt;The text you see here is a Product Description. Every product has a price, a weight, a picture and a description.  To edit the description of this product or to create a new product you can go to the &lt;a href=\"/admin/products\"&gt;Products Tab&lt;/a&gt; of the administration menu.&lt;/p&gt;\n&lt;p&gt;Once you have mastered the creation and editing of products you will want your products to show up on your Shopify site.  There is a two step process to do this.&lt;/p&gt;\n&lt;p&gt;First you need to add your products to a Collection.  A Collection is an easy way to group products together. If you go to the &lt;a href=\"/admin/collections\"&gt;Collections Tab&lt;/a&gt; of the administration menu you can begin creating collections and adding products to them.&lt;/p&gt;\n&lt;p&gt;Second you&amp;#8217;ll need to create a link from your shop&amp;#8217;s navigation menu to your Collections. You can do this by going to the &lt;a href=\"/admin/links\"&gt;Navigations Tab&lt;/a&gt; of the administration menu and clicking on &amp;#8220;Add a link&amp;#8221;.&lt;/p&gt;\n&lt;p&gt;Good luck with your shop!&lt;/p&gt;",
        "vendor": "Shopify",
        "product_type": "Shirts",
        "images": [],
        "tags": "Demo, T-Shirt",
        "variants": [{
            "updated_at": "2010-05-14T02:02:42Z",
            "product_id": "11968562",
            "taxable": null,
            "title": "Medium",
            "fulfillment_service": null,
            "price": "19.00",
            "inventory_management": null,
            "inventory_policy": null,
            "requires_shipping": null,
            "grams": null,
            "position": null,
            "option3": "",
            "option2": "",
            "option1": "Medium",
            "id": "30426612",
            "inventory_quantity": 5,
            "created_at": "2010-05-14T02:02:42Z",
            "compare_at_price": null,
            "sku": null
        }],
        "options": null,
        "id": "11968562",
        "template_suffix": null,
        "handle": null,
        "created_at": "2010-05-14T02:02:42Z",
        "published_at": null
    }]
}

</pre>

## Get a product by id

Request

<pre>GET {base_url}/products/{product_id}.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
    "product": {
        "updated_at": "2010-05-14T02:02:42Z",
        "title": "Vision-oriented exuding adapter",
        "body_html": "&lt;p&gt;So this is a product.&lt;/p&gt;\n&lt;p&gt;The text you see here is a Product Description. Every product has a price, a weight, a picture and a description.  To edit the description of this product or to create a new product you can go to the &lt;a href=\"/admin/products\"&gt;Products Tab&lt;/a&gt; of the administration menu.&lt;/p&gt;\n&lt;p&gt;Once you have mastered the creation and editing of products you will want your products to show up on your Shopify site.  There is a two step process to do this.&lt;/p&gt;\n&lt;p&gt;First you need to add your products to a Collection.  A Collection is an easy way to group products together. If you go to the &lt;a href=\"/admin/collections\"&gt;Collections Tab&lt;/a&gt; of the administration menu you can begin creating collections and adding products to them.&lt;/p&gt;\n&lt;p&gt;Second you&amp;#8217;ll need to create a link from your shop&amp;#8217;s navigation menu to your Collections. You can do this by going to the &lt;a href=\"/admin/links\"&gt;Navigations Tab&lt;/a&gt; of the administration menu and clicking on &amp;#8220;Add a link&amp;#8221;.&lt;/p&gt;\n&lt;p&gt;Good luck with your shop!&lt;/p&gt;",
        "vendor": "Shopify",
        "product_type": "Shirts",
        "images": [],
        "tags": "Demo, T-Shirt",
        "variants": [{
            "updated_at": "2010-05-14T02:02:42Z",
            "product_id": "11968542",
            "taxable": null,
            "title": "Medium",
            "fulfillment_service": null,
            "price": "19.00",
            "inventory_management": null,
            "inventory_policy": null,
            "requires_shipping": null,
            "grams": null,
            "position": null,
            "option3": "",
            "option2": "",
            "option1": "Medium",
            "id": "30426592",
            "inventory_quantity": 5,
            "created_at": "2010-05-14T02:02:42Z",
            "compare_at_price": null,
            "sku": null
        }],
        "options": null,
        "id": "11968542",
        "template_suffix": null,
        "handle": null,
        "created_at": "2010-05-14T02:02:42Z",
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
  "count": 100
}

</pre>