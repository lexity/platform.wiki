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
  <td>The name of the product.</td>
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
  <td><code>limit</code></td>
  <td>Limit of number of orders in the response.</td>
  <td>Defaults to <code>50</code>, maximum allowed value is <code>250</code>.</td>
</tr>
<tr>
  <td><code>page</code></td>
  <td>For paginated responses, the page to show.</td>
  <td>Defaults to <code>1</code>.</td>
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

## Get all orders

Request

<pre>GET {base_url}/orders.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  orders: [
    {
      gateway: null,
      fulfillment_status: null,
      cancelled_at: null,
      created_at: "2013-04-08T18:54:36Z",
      note_attributes: null,
      tax_lines: null,
      billing_address: null,
      total_discounts: null,
      cart_token: null,
      total_price: "42.51",
      financial_status: null,
      cancel_reason: null,
      total_weight: null,
      landing_site: "http://www.example.com?source=abc",
      name: null,
      id: "913564272",
      customer: null,
      browser_ip: "0.0.0.0",
      subtotal_price: null,
      order_number: "1042",
      shipping_address: null,
      token: null,
      total_line_items_price: "38.0",
      discount_codes: null,
      note: null,
      line_items: [
        {
          fulfillment_status: null,
          grams: "200",
          sku: "ALSKNIVUHOEWNN",
          id: "380580514",
          name: null,
          requires_shipping: null,
          fulfillment_service: null,
          variant_title: "Medium",
          variant_id: "30426592",
          quantity: 1,
          title: "Vision-oriented exuding adapter",
          vendor: "Apple",
          price: "199.0",
          product_id: 4
        },
        {
          fulfillment_status: null,
          grams: "200",
          sku: "IPOD2008RED",
          id: "518995019",
          name: null,
          requires_shipping: null,
          fulfillment_service: null,
          variant_title: "iPod nano - Red",
          variant_id: "49148385",
          quantity: 1,
          title: "iPod nano - Red",
          vendor: "Apple",
          price: "199.0",
          product_id: 4
        }
      ],
      email: "bob.norman@hostmail.com",
      shipping_lines: null,
      payment_details: null,
      taxes_included: null,
      processing_method: null,
      fulfillments: null,
      number: null,
      currency: "USD",
      closed_at: null,
      total_tax: null,
      buyer_accepts_marketing: null,
      referring_site: "http://www.otherexample.com",
      updated_at: "2013-04-08T18:54:36Z"
    }
  ]
}


</pre>

## Get an order by id

Request

<pre>GET {base_url}/orders/{order_id}.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "order": {
    "cart_token": null,
    "token": null,
    "landing_site": "http://www.example.com?source=abc",
    "customer": null,
    "closed_at": null,
    "processing_method": null,
    "updated_at": "2013-04-08T18:54:36Z",
    "tax_lines": null,
    "currency": "USD",
    "total_tax": null,
    "shipping_lines": null,
    "total_line_items_price": "398.0",
    "created_at": "2013-04-08T18:54:36Z",
    "fulfillment_status": null,
    "cancelled_at": null,
    "browser_ip": "0.0.0.0",
    "total_price": "409.94",
    "financial_status": null,
    "number": null,
    "buyer_accepts_marketing": null,
    "shipping_address": null,
    "referring_site": "http://www.otherexample.com",
    "gateway": null,
    "fulfillments": null,
    "total_weight": null,
    "note_attributes": null,
    "id": "450789469",
    "order_number": "1",
    "cancel_reason": null,
    "discount_codes": null,
    "payment_details": null,
    "taxes_included": null,
    "email": "bob.norman@hostmail.com",
    "line_items": [
      {
        "title": "IPod Nano - 8GB",
        "quantity": 1,
        "grams": "200",
        "product_id": 4,
        "fulfillment_service": null,
        "fulfillment_status": null,
        "variant_title": "Green",
        "vendor": "Apple",
        "id": "466157049",
        "variant_id": "39072856",
        "price": "199.0",
        "name": null,
        "sku": "IPOD2008GREEN",
        "requires_shipping": null
      }, {
        "title": "IPod Nano - 8GB",
        "quantity": 1,
        "grams": "200",
        "product_id": 4,
        "fulfillment_service": null,
        "fulfillment_status": null,
        "variant_title": "Red",
        "vendor": "Apple",
        "id": "518995019",
        "variant_id": "49148385",
        "price": "199.0",
        "name": null,
        "sku": "IPOD2008RED",
        "requires_shipping": null
      }
    ],
    "billing_address": null,
    "note": null,
    "subtotal_price": null,
    "name": null,
    "total_discounts": null
  }
}

</pre>

## Count orders

Request

<pre>GET {base_url}/orders/count.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "count": 1
}

</pre>