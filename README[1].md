# Alwaan Sweets & Bakers website
Open index.html in a browser, or upload the folder to any static host.

## Before launch (js/products.js)
- Set whatsapp (country code, digits only), phone, address, hours, deliveryFee.
- Replace sample products and prices. Put your photos in images/ and set each product's image.

## Online payment
Needs a small server with your gateway account (for example Safepay or PayFast). Set paymentEndpoint.
It receives {customer, items:[{id,qty}]} and returns {checkoutUrl}.
The server must price items from its own product list, keep secret keys, validate input,
save the order and confirm payment through the gateway's signed webhook.

## Admin
PRODUCTS is one array of plain objects, ready to move to a database or admin API.
