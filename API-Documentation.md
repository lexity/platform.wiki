# Welcome

The Lexity App Platform for Ecommerce is only a few steps away. This guide is designed to help you understand Lexity's APIs and to figure out how to use Lexity in order to distribute your services and applications to SMBs from Shopify to Magento with a single development cost.

***

# Lexity API Concept Overview

The Lexity API is a [RESTful](http://en.wikipedia.org/wiki/Representational_State_Transfer) API implemented in JSON on top of HTTP. Lexity provides read-write access to a collection of ecommerce-related objects (e.g. products, orders, script tags) via the verbs GET/POST/PUT/DELETE. With these APIs, developers should be able to interact with store's products, monitor inventory, dynamically modify the store's website, etc., using one common API for stores on all platforms.

## What we mean when we say _Store_

Lexity has integrations with a number of store platforms (Shopify, Magento, and many [others](http://lexity.com/partners/platforms)) and has normalized the varied data provided by each of these platforms in order to create a representation of a _Store_. As an API developer, you will interact with a Lexity store, which in turn interacts with a store on any one of these platforms.

In the process of developing our cross-platform app store, we have seen the pain involved in figuring out how to get a list of products from the different (or non-existent) APIs of Shopify, Etsy and XCart. We know how difficult it is to get the owners of these websites to put a script tag in the correct place on their site, especially when the store template language differs and the template editor is located in entirely different places on, e.g., Magneto and ProStores.

Lexity has persevered through this developer maze in order to create our own [App Gallery](http://lexity.com/apps). As a third-party app developer, you are the beneficiary of this&mdash;with our API, you don't even need to know the store's platform in order to write your application.

The one caveat about working with different store platforms is that they do not all provide the same features and abilities. To address this, Lexity has defined a set of _Capabilities_ and _Requests_ which in turn define the needs and wants of your application. Your requests of capabilities define which stores will be work properly with your application.

## Cross-platform development using _Capabilities_ and _Requests_

Each store platform has its own strengths and limitations, which we have codified into a set of _Capabilities_. The current list of capabilities in the Lexity API include:

<table>
<thead><tr><th>Capability</th><th>Description</th><th>Notes</th></thead>
<tbody>
  <tr>
    <td><code>write_script_tag</code></td>
    <td>The ability to include a Javascript code snippet on every page of the store's website</td>
    <td />
  </tr>
  <tr>
    <td><code>read_script_tag</code></td>
    <td>The ability to determine if a Javascript code snippet (added via the <code>write_script_tag</code> capability) is on the store's website</td>
    <td />
  </tr>
  <tr>
    <td><code>separate_domain</code></td>
    <td>Whether the store has its own domain (the store’s url is "http://name.store.com" or "http://specific-store.com" instead of "http://marketplace.com/store-x")</td>
    <td />
  </tr>
  <tr>
    <td><code>read_products</code></td>
    <td>The ability to read data (product URLs, descriptions, inventory, etc.) about products from the store’s product catalog</td>
    <td><i>coming soon</i></td>
  </tr>
  <tr>
    <td><code>write_products</code></td>
    <td>The ability to edit data (descriptions, inventory counts, etc.) about a product in the store’s product catalog</td>
    <td><i>coming soon</i></td>
  </tr>
  <tr>
    <td><code>read_orders</code></td>
    <td>The ability to read the store’s order history</td>
    <td><i>coming soon</i></td>
  </tr>
</tbody>
</table>

Capabilities are required for certain API calls, and performing certain API calls on a store that does not allow a capability will result in an error.

As an app-developer, you need to decide which capabilities your app needs in order to run properly. You can do this by looking at which of the API endpoints you intend to use. From the above list of capabilities, an app makes a certain _requests_ for each capability. The type of request is one of the following:

<table>
<thead><tr><th>Request</th><th>Description</th></thead>
<tbody>
  <tr>
    <td><code>required</code></td>
    <td>The store must provide this capability in order for this application to work (but the capability need not be available immediately)</td>
  </tr>
  <tr>
    <td><code>required_for_setup</code></td>
    <td>The store must provide this capability in order for this application to work. Furthermore, this capability must be "usable" immediately after app setup in order for the application to work at all.</td>
  </tr>
  <tr>
    <td><code>optional</code></td>
    <td>This capability is not required in order for the application to work, but if the capability is provided, it will improve the functionality of the application.</td>
  </tr>
  <tr>
    <td>(blank)</td>
    <td>If you don’t request a capability, then you do not need this capability. It also means that you have no guarantee on being able to use this capability.</td>
  </tr>
</tbody>
</table>