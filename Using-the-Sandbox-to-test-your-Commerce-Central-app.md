Once you create an account on [Commerce Central](http://commercecentral.lexity.com/), you'll have an app dashboard with all of the essential information about your app.  Click on the name of your app in the left-hand navigation pane to see it.

The top of this page shows a preview of the app card that will appear in the Commerce Central app gallery for your app, with the app metadata that you've provided.  Below that are the API credentials that you will need to code against the Commerce Central API.  These comprise the `app token` and the `app secret`.  The `app token` is your app's "username" in the system, the way that your app identifies itself.  The `app secret` is known only to you and to Yahoo.  It is used for generating passwords and should otherwise be kept hidden.

At the bottom of the app dashboard is the "test account" section.  Each app developer is automatically given a testing account to begin developing their app against.  This part of the dashboard gives you all of the information you need to interact with the testing app: the `store id` and the `connection password`.  It also has some code prewritten for you to make integration easier.

The `store id` is a short string that is used in API calls to identify which store you want to interact with.  The `connection password` is a store- and app-specific password for authenticating your API calls.

Commerce Central API calls provide a simple REST interface for data about a store.  They use HTTP basic auth, with your `app token` as the username and the `connection password` as the password.  Each call builds on a base URL, which looks like this:

    [app token]:[connection password]@sandbox-api.lexity.com/api/v1/store/[store id]