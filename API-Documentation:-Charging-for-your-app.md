Yahoo Commerce Central supports multiple Billing API endpoints that allow app developers create and activate application charge through the Commerce Central on-boarding flow.  This allows you to integrate app payment within the existing customer installation flow, improving conversions and simplifying revenue share calculation and month-end reporting.

We currently support two types of charges:

- **[Application Charge](https://github.com/lexity/platform/wiki/API-Documentation:Billing:-Application-Charge-APIs)** – to charge your customer on a on-demand basis for the application & add-ons being purchased. 

- **[Recurring Application Charge](https://github.com/lexity/platform/wiki/API-Documentation:Billing:-Recurring-AppCharge-APIs)** - to charge your customer on a recurring monthly billing cycle.

We strongly recommend you to use our Billing API instead of other third-party solutions to bill your users.

## How it works
When a user installs your app from Yahoo Commerce Central App Gallery, Yahoo Commerce Central redirects them to _**welcome url**_ of your app and the charge will be created. Please check [New Customer App Installations](https://github.com/lexity/platform/wiki/API-Documentation#new-customer-app-installations) for more details. 
In order to integrate with our charging system, you need to identify a url from your side to create the charge upon app installation. Your app can then use the Billing API and its associated multi-step flow to create and activate charge for your app.

1. When users install your app, Yahoo Commerce Central will redirect them to the app _**welcome url**_ to receive charge information in the response payload.

2. In order to integrate with our charging system, you need to identify a _**welcome url**_ at your end to create the charge (e.g. upon app installation, individual purchase, etc.).

3. When users install your app, Yahoo Commerce Central will call your _**welcome url**_  to receive the charge information in response payload.

4. Commerce Central will verify the charge and return a _**confirmation_url**_ that redirects users to accept/decline the charges.

5. When a user accepts/declines the charge they will be sent to a _**return_url**_ that you specified.  

6. If the user accepted your charge, your app needs to _**activate**_ the charge to get paid. The charge will not be activated in our billing system if the activation call did not occur explicitly or failed and you will not get paid.

4. To know whether a charge was accepted or denied, you can make a _**getcharge**_ API call by charge-id.

5. If _**getcharge**_  response was confirmed, you can activate the charge by making the _**activate**_ API call. This is when the merchant would actually be charged. 

NOTE: 
You have _**48 hours**_ to activate the confirmed charges following which the un-activated charges get deleted and you will need to go through the entire flow again.

The details of the APIs can be found at [Recurring-AppCharge-APIs](https://github.com/lexity/platform/wiki/API-Documentation:Billing:-Recurring-AppCharge-APIs) and [Application-Charge-APIs](https://github.com/lexity/platform/wiki/API-Documentation:Billing:-Application-Charge-APIs) depending on the type of charge required.

NOTE: 
- For any billing period only one application charge is active. New charge gets activated only from the next billing cycle.
- Prorated charges for cancellations are applicable only for the recurring application charge plan and not for one-time payment charge.

## Getting Started

Currently, all you need to do to get started with direct pay is to email ycc-dev@yahoo-inc.com, indicating your interest along with your app information.  We'll work closely with you to set up your pricing plans within our system and walk you through the flow. Concurrently, you can continue to work on your app developments.

## Multiple Tier Charges

If you have complicated charge model including multiple tiers of recurring charges and multiple tiers of usages charges or a combination of both, then send an email to ycc-dev@yahoo-inc.com. We can help you to set up your pricing plans within our system.