
Yahoo Commerce Central has billing APIs to create and activate application charges. It supports billing of third-party apps through Commerce Central onboarding flow.  This allows you to integrate app payment within the existing customer installation flow, improving conversions and simplifying revenue share calculation and month-end reporting. 

We currently support two types of charges:

- **[RecurringApplicationCharge](https://github.com/lexity/platform/wiki/API-Documentation:-Billing:-RecurringApplicationCharge)** - to bill your users on a recurring 30-day billing cycle.
- **[UsageCharge](https://github.com/lexity/platform/wiki/API-Documentation:-Billing:-UsageCharge)** – to charge merchants for your product on usage basis. 

We strongly recommend you to use our Billing API instead of other third-party solutions to bill your users.

## How it works

When users install your app from Yahoo Commerce Central app gallery page, the charge will be created. Installing app is a multi-step process. Please check [New Customer App Installations](https://github.com/lexity/platform/wiki/API-Documentation#new-customer-app-installations) for detail.  

To integrate with our charging system, you need to identify a url from your side to create the charge (e.g. upon app installation, individual purchase, etc.).

1. When users install your app,  Yahoo Commerce Central will call your url to receive the charge information in response payload. 

2. Commerce Central will verify the charge and return a confirmation_url that will redirect the users to accept/decline the charge.

3. When a user accepts/declines the charge they will be sent to a return_url that you specified. The return_url contains the charge id.

4. If the user accepts your charge, your app need to activate the charge id to get paid. The charge will not be activated in our billing system if the activation call not happens or fails and you will not get paid.

## Getting Started

Currently, all you need to do to get started with Direct Pay is to send an email to ycc-dev@yahoo-inc.com, indicating your interest and your app.  We'll work closely with you to set up your pricing plans within our system and walk through the flow. In parallel, you can continue to work on your app.

## Multiple tiers Charges

If you have complicated charge model including multiple tiers recurring charges and multiple tiers usages charges or combination on both, Please send an email to ycc-dev@yahoo-inc.com. We can help you to set up your pricing plans within our system.
