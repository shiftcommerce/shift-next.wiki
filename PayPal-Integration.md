## Overview

The PayPal integration is divided into two, that is, the client-side and server-side integrations. Both these integrations use [version 2 of the PayPal API](https://developer.paypal.com/docs/api/orders/v2/).

### Client-side Integration

The client-side integration contains logic for the PayPal button displayed in `Checkout step 1 - Payment Method`. The logic for rendering the button is located in `./src/objects/paypal-button.js` - in the `shift-react-components` package.

For the integration to work, the `PAYPAL_CLIENT_ID` environment variable needs to be set. This is required when loading the PayPal SDK script - 

`https://www.paypal.com/sdk/js?client-id=${payPalClientID}&currency=GBP&intent=authorize&commit=false&disable-funding=credit,sepa&disable-card=amex,visa,mastercard,discover,jcb,elo,hiper`

[PayPal Docs](https://developer.paypal.com/docs/checkout/)

### Server-side Integration

The process of updating the order total as well as authorising the order in PayPal is handled on the server-side by the custom `PayPalClient` library in `./src/lib/paypal-client.js` - in the `shift-next` package. This package utilises the [@paypal/checkout-server-sdk](https://www.npmjs.com/package/@paypal/checkout-server-sdk) NodeJS package.

In order for the server-side integration to work, these environment variables need setting - `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET` & `ENABLE_PAYPAL_LIVE_ENVIRONMENT` (boolean).

The process of updating the order total in PayPal occurs in `Checkout step 3 - Shipping Method` after the customer has selected their desired shipping method and clicked the `Review Your Order` button.

When the request to update the total is successful, the customer is then redirected to `Checkout step 5 - Review & Submit` were they can review all the information associated with their order, eg. `shippingAddress` etc. When the `Place Order` button is clicked, the process of authorising the order in PayPal is initiated and when successful, a payment transaction is created as part of the order creation process in the Platform (logic handled in `./src/express/order-handler.js` - in the `shift-next` package). 

