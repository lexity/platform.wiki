
Yahoo Commerce Central supports billing of third-party apps through the Commerce Central onboarding flow.  This allows you to integrate app payment within the existing customer installation flow, improving conversions and simplifying revenue share calculation and month-end reporting.

## Getting Started

Currently, all you need to do to get started with Direct Pay is to send an email to ycc-dev@yahoo-inc.com, indicating your interest and your app.  We'll work closely with you to set up your pricing plans within our system.  In parallel, you can continue to work on your app.  This process typically takes 1-2 weeks.

## App Installation

Users will complete payment and be redirected to an endpoint that you've registered with us.  Details of how this works can be found at [New Customer App Installations](https://github.com/lexity/platform/wiki/API-Documentation#new-customer-app-installations).  The only change with Direct Pay will be the inclusion of a `planName` parameter.  This parameter will also be part of the signature computed to certify the request is genuine, and originates from Yahoo Commerce Central.

## Cancelling an App

Since payment information resides with Yahoo, Commerce Central must be notified of all app/plan cancellations.  The simplest way to do this is to have Commerce Central handle the app uninstallation directly.  You may simply link a user back to Yahoo Commerce Central for cancellation.  In the future, you'll also be able to cancel subscriptions via API.

## Limitations

Direct Pay is a new system, and we're working hard to roll out additional support.  However, at present there are some limitations in the pricing models that Direct Pay can support.  Direct Pay will *only* work with the following forms of payment:

- Recurring monthly fees (including a one-time setup cost)
- Multiple pricing tiers, recurring

Budget-based billing, microtransactions or "in-app" purchaess are not supported at this time.  In addition, tier changes are also not currently supported, but we're working to add this feature soon.
