[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    order

### Associated _Capabilities_

    read_orders

### Object Description

An **Order** is the purchase of one or more **Product Variants** from the merchant.  (Recall that products cannot be purchased - only product variants).

The Lexity implementation of this API is intended to be familiar to Shopify developers, and so the fields that an order may contain are the same as those currently offered by Shopify.  Because we do not store all of the data that Shopify does, some of these fields may be null.  The provided fields are:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>billing_address</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>browser_ip</code></td>
  <td>The IP address of the customer's browser.</td>
  <td></td>
</tr>
<tr>
  <td><code>buyer_accepts_marketing</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>cancel_reason</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>cancelled_at</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>cart_token</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>closed_at</code></td>
  <td>The date and time when the order was closed, or <code>null</code>.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>created_at</code></td>
  <td>The date and time that the order was created.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>currency</code></td>
  <td>The three letter currency code of the currency used to pay.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO4217">ISO 4217</a></td>
</tr>
<tr>
  <td><code>customer</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>discount_codes</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>email</code></td>
  <td>The customer's email, if provided.</td>
  <td></td>
</tr>
<tr>
  <td><code>financial_status</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>fulfillment_status</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>fulfillments</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>gateway</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>id</code></td>
  <td>A string holding the platform-specific unique order id.</td>
  <td></td>
</tr>
<tr>
  <td><code>landing_site</code></td>
  <td>The URL of the first page in the store that the customer visited.</td>
  <td></td>
</tr>
<tr>
  <td><code>line_items</code></td>
  <td>An array of items that were purchased.</td>
  <td>See below for the layout of these items.</td>
</tr>
<tr>
  <td><code>name</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>note</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>note_attributes</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>number</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>order_number</code></td>
  <td>TODO</td>
  <td></td>
</tr>
<tr>
  <td><code>payment_details</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>processing_method</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>referring_site</code></td>
  <td>The URL of the site which referred the customer to the store.</td>
  <td></td>
</tr>
<tr>
  <td><code>shipping_address</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>shipping_lines</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>subtotal_price</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>tax_lines</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>taxes_included</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>token</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>total_discounts</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>total_line_items_price</code></td>
  <td>The sum of the prices of the items, usually just the subtotal of the order.</td>
  <td></td>
</tr>
<tr>
  <td><code>total_price</code></td>
  <td>The total price of the order, after tax, shipping, etc.</td>
  <td></td>
</tr>
<tr>
  <td><code>total_tax</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>total_weight</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>updated_at</code></td>
  <td>The date and time that the order was last updated.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
</tbody></table>

Support for these fields may vary among the different platforms we support.

## The <code>line_items</code> field:

<code>line_items</code> lists all of the separate product variants that were purchased in this order.  It is an array of objects, each with the following properties:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tr>
  <td><code>fulfillment_service</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>fulfillment_status</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>grams</code></td>
  <td>This item's weight in grams.</td>
  <td></td>
</tr>
<tr>
  <td><code>id</code></td>
  <td>A string containing the platform-specific unique product variant id.</td>
  <td></td>
</tr>
<tr>
  <td><code>price</code></td>
  <td>The price of this item.</td>
  <td></td>
</tr>
<tr>
  <td><code>product_id</code></td>
  <td>The platform-specific unique identifier for product this item is a variant of.</td>
  <td></td>
</tr>
<tr>
  <td><code>quantity</code></td>
  <td>The number of these items purchased.</td>
  <td></td>
</tr>
<tr>
  <td><code>requires_shipping</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
<tr>
  <td><code>sku</code></td>
  <td>The SKU for this item.</td>
  <td>A string decided upon by the merchant - you cannot count on uniqueness between stores.</td>
</tr>
<tr>
  <td><code>title</code></td>
  <td>The name of this item.</td>
  <td></td>
</tr>
<tr>
  <td><code>variant_id</code></td>
  <td>A platform-specific unique string identifying this product variant.</td>
  <td></td>
</tr>
<tr>
  <td><code>variant_title</code></td>
  <td>The name of this product variant.</td>
  <td></td>
</tr>
<tr>
  <td><code>vendor</code></td>
  <td>The manufacturer of the product.</td>
  <td></td>
</tr>
<tr>
  <td><code>name</code></td>
  <td>Always <code>null</code>.</td>
  <td>Not yet supported.</td>
</tr>
</table>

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