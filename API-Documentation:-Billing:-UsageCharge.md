# UsageCharge

[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Description

A fixed one time charge request is to charge a merchant service usage. The request includes

 * plan_name - charge name appears on owners invoice
 * plan_price - the one time usage price your application charging
 * redirect_url - the url Yahoo Commerce Central redirecting the merchant to after they accepted or declined the charge

### Workflow

**App Installation**

 * Merchant clicks install app button in Yahoo Commerce Central app gallery page.

 * Commerce Central will send request to third party url to get the charge information.

 * Commerce Central receives the UsageCharge response from third party and verify the charge.

 * An UsageCharge will be created with pending status on Commerce Central side. Commerce Central will send charge id to third party app with the confirmation_url where merchants accept or decline the charge. 

 * Proceed by redirecting the merchant to the confirmation_url, merchant will accept or decline the charge. The UsageCharge will be in accepted or declined state based on merchant's selection.

 * Commerce Central redirects the merchant to the return_url which is set in the UsageCharge request. 

 * Third party app calls Commerce Central to activate the charge id if merchants accept the charge.

**Multiple Usage Charges**
 * If your app is installed by merchant and in active state, multiple usage charges is supported to charge merchant based on the merchant usage. Third party app just need to call update charge url multiple times.
 * If the app is uninstalled by merchant, the usage charge is not allowed to charge merchant.

### UsageCharge billing cycle
 * Commerce Central bills merchant immediately for UsageCharge once the charge is accepted by merchant and activated by third party app. 
 * UsageCharge can be called multiple times for different usage charge. Each call will generate an invoice to merchant.

# Available API Interactions


## Change recurring charge

Request

<pre>PUT https://developers.commercecentral.luminate.com/admin/v1/charges/change.json</pre>

Request data

<pre>
{
	"applicationCharge": {
		"plan_type": "one-time",
		"plan_price": 9.99,
		"return_url": "http://your_app.com",
                "plan_name": "my usage plan"
	}
}
</pre>

Example response

<pre>HTTP/1.1 200 OK
{  "version":"1.0",
   "applicationCharge":
     {
       "createdAt":"2016-09-27 18:53:52",
       "test":"false",
       "price":"20.99",
       "chargeId":"14750024276",
       "appName":"your_app",
       "name":"my usage charge",
       "returnUrl":"http://abc.xyz",
       "type":"one-time",
       "updatedAt":"2016-09-27 18:53:52","status":"active"
    }
}
</pre>

## Activate recurring charge

Request

<pre>PUT https://developers.commercecentral.luminate.com/admin/v1/charges/activate.json</pre>

Request data

<pre>
{
	"applicationCharge": {
		"chargeId": "14750024276"
	}
}
</pre>

Example response

<pre>HTTP/1.1 200 Created
{
  "version":"1.0",
  "applicationCharge":
    {
       "chargeId":"14750024276"
    }
}
</pre>

## Cancel recurring charge

Request

<pre>DELETE https://developers.commercecentral.luminate.com/admin/v1/charges/cancel.json</pre>

Request data

<pre>

<pre>
{
	"applicationCharge": {
		"chargeId": "14750024276"
	}
}
</pre>
</pre>

Example response

<pre>HTTP/1.1 200 Ok
</pre>