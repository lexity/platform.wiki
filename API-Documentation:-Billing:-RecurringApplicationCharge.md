# RecurringApplicationCharge

[Go back](http://github.com/lexity/platform/wiki/API-Documentation) to read introductory information and usage guidelines about the API.

### Description

RecurringApplicationCharge request is to charge a merchant recurring fee on monthly basis. The request includes 

 * plan_name - charge name appears on owners invoice
 * plan_price - the price your application charging
 * redirect_url - the url Yahoo Commerce Central redirecting the merchant to after they accepted or declined the charge

### Workflow

**App Installation**

 * Merchant clicks install app button in Yahoo Commerce Central app gallery page.

 * Commerce Central will send request to third party url to get the charge information.

 * Commerce Central receives the RecurringApplicationCharge request from third party and verify the charge.

 * A recurring charge will be created with pending status on Commerce Central side. Commerce Central will send charge id to third party app with the confirmation_url where merchants accept or decline the charge. 

 * Proceed by redirecting the merchant to the confirmation_url, merchant will accept or decline the charge. The recurring charge will be in accepted or declined state based on merchant's selection.

 * Commerce Central redirects the merchant to the return_url which is set in the RecurringApplicationCharge request. 

 * Third party app calls Commerce Central to activate the charge id if merchants accept the charge.

**Upgrade/Downgrade RecurringApplicationCharge**

  Each merchant can only have one recurring charge per application. When a 
  new RecurringApplicationCharge is activated, the existing recurring charge 
  will be cancelled and replaced by the new charge.

**Cancel RecurringApplicationCharge**

 * Merchant uninstall the app 
 
 * The RecurringApplicationCharge will be cancelled and status is set to cancelled. The billing cycle is stopped.
 
### RecurringApplicationCharge billing cycle

<table><thead><tr><th>Field</th><th>Description</th><th>Notes</th></tr></thead>
<tbody>
<tr>
  <td><code>Day 0</code></td>
  <td>Merchant sign up</td>
  <td>Yahoo Commerce Central billing cycle starts</td>
</tr>
<tr>
  <td><code>Day 30</code></td>
  <td>Merchant is invoiced</td>
  <td>App charge appears for the first time</td>
</tr>
<tr>
  <td><code>Day 31</code></td>
  <td>Recurring charge cycle restarts</td>
  <td>Recurring charge is added to merchant's next invoice</td>
</tr>
<tr>
  <td><code>Day 60</code></td>
  <td>Merchant is invoiced</td>
  <td>App charge appears for the second time</td>
</tr>
</tbody></table>

# Available API Interactions

## Add recurring charge
Charge request to third party app

<pre>POST <APP_DEVELOPER API></pre>

Request data

<pre>
{
	"applicationCharge": {
                "store_url" : "<store_url>",
                "store_email":"<store_email>",
                "redirect_url": "<COMMERCECENTRAL_URL_REDIRECT>"
	}
}
</pre>
Example request

<pre>HTTP/1.1 200 OK
{
	"applicationCharge": {
           "store_url" : "http://clothes.store",
           "store_email" : "steve@clothes.store",
           "redirect_url": "https://embed.commercecentral.luminate.com/embed/apps/sample_app/set_tier?ycc_crumb=1234567"
	}
}
</pre>

Example application recurring charge response from third party

<pre>HTTP/1.1 200 OK
{
	"applicationCharge": {
		"plan_type": "recurring",
		"plan_price": 9.99,
		"return_url": "http://your_app.com",
		"plan_name": "my recurring plan"
	}
}
</pre>

## Confirm recurring charge
Request

<pre>POST <APP_DEVELOPER API></pre>

Example Request data

<pre>
{
  "applicationCharge": {
    "charge_id": "14750024276",
    "decorated_return_url": "http://your_app.com/?charge_id=14750024276",
    "createdAt":"2016-09-27 18:53:52",
    "appName":"your_app",
    "status":"confirmed",
    "store_public_id":"YS.123abc",
    "confirmation_url":"https://developers.commercecentral.luminate.com/admin/v1/confirmation?id=14750024276"
  }
}
</pre>

## Change recurring charge

Request

<pre>PUT https://developers.commercecentral.luminate.com/admin/v1/charges/change.json</pre>

Request data

<pre>
{
	"applicationCharge": {
		"store_url": "http://clothes.store",
		"plan_type": "recurring",
		"plan_price": 20.99,
		"return_url": "http://your_app.com",
		"plan_name": "my recurring plan"
	}
}
</pre>

Example response

<pre>HTTP/1.1 200 OK
{  "version":"1.0",
   "applicationCharge":
     {
       "createdAt":"2016-09-27 18:53:52",
       "price":"20.99",
       "chargeId":"14750024276",
       "appName":"your_app",
       "name":"my recurring plan",
       "returnUrl":"http://your_app.com/?charge_id=14750024276",
       "type":"monthly",
       "updatedAt":"2016-09-27 18:53:52",
       "status":"active"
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

## Cancel recurring charge and deactivate app

Request

<pre>DELETE https://developers.commercecentral.luminate.com/admin/v1/charges/cancel.json</pre>

Request data
<pre>
{
	"applicationCharge": {
		"chargeId": "14750024276"
	}
}
</pre>

Example response

<pre>HTTP/1.1 200 Ok
</pre>