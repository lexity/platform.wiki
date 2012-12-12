[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Object name

    image

### Associated _Capabilities_

    read_products

### Object Description

A **Product Image** is an image attached to a product.

Product images are always attached to products, and so our API only permits querying for the images of a particular product, not all images offered by a store.

The Lexity implementation of this API is intended to be familiar to Shopify developers, and so the fields that a product may contain are the same as those currently offered by Shopify.  Because we do not store all of the data that Shopify does, some of these fields may be null.  The provided fields are:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>created_at</code></td>
  <td>The date that the image was created.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>id</code></td>
  <td>A string containing the platform-specific unique image id.</td>
  <td></td>
</tr>
<tr>
  <td><code>position</code></td>
  <td>If supported, the priority of this image in a product slideshow or gallery.</td>
  <td>As a rough heuristic, a lower image position value may indicate a more important or central image for a product.  However, the meaning of this field may vary widely between the platforms we support.</td>
</tr>
<tr>
  <td><code>product_id</code></td>
  <td>The id of the product of which this is an image.</td>
  <td></td>
</tr>
<tr>
  <td><code>updated_at</code></td>
  <td>The date the image was last updated.</td>
  <td>Format: <a href="http://en.wikipedia.org/wiki/ISO_8601">ISO 8601</a></td>
</tr>
<tr>
  <td><code>src</code></td>
  <td>The url that this image can be found at.</td>
  <td></td>
</tr>
</tbody></table>

Support for these fields may vary among the different platforms we support.

### Query Parameters Available for this Object:

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>since_id</code></td>
  <td>Only show images with <code>id</code> greater than this value.</td>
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

## Get all images for a product

Request

<pre>GET {base_url}/products/{product_id}/images.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK



</pre>

## Get a image by id

Request

<pre>GET {base_url}/products/{product_id}/images/{image_id}.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK



</pre>

## Count images

Request

<pre>GET {base_url}/images/count.json</pre>

Request data

<pre>(empty)</pre>

Example response

<pre>HTTP/1.1 200 OK

{
  "count": 1
}

</pre>
