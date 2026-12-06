# Acceptance Criteria

## Search products by name

- Given the catalogue contains matching products, when the shopper enters a product name, then matching products are displayed.
- Given no product matches, when the shopper searches, then a clear no-results message is shown.

## Add, remove and update items in cart

- Given a product is in stock, when the shopper selects Add, then the product appears in the cart with quantity one.
- Given an item is in the cart, when the shopper changes quantity, then the line total and cart total update.

## Pay online with UPI or card

- Given the cart is valid, when payment succeeds, then an order confirmation and order number are shown.
- Given the payment gateway declines the payment, when checkout completes, then no order is created and the shopper sees a retry message.

## Choose a delivery slot

- Given delivery slots are available, when the shopper selects one, then the slot is reserved for the checkout session.
- Given all slots are full, when the shopper opens delivery selection, then the application asks the shopper to choose another date.

## Track order status live

- Given an order has been dispatched, when the shopper opens tracking, then the current status and latest location are displayed.
- Given location data is temporarily unavailable, when tracking loads, then status remains visible with a location-unavailable message.
