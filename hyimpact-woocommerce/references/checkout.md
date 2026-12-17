# Cart and checkout

## Checklist

Score each pass, weak or fail with evidence: the page content, the store setup, or "best practice" (inference). Some checks need a person to place a test order: list them under "Needs a person".

### Friction

- K1 Guest checkout is allowed (no account needed to buy). Not readable through the plugin: needs a person, WooCommerce > Settings > Accounts and Privacy.
- K2 The checkout asks only what's needed: no company or second address line made required, order notes optional, phone optional unless delivery needs it. From the checkout block's settings in the page content.
- K3 Shipping costs and delivery or pickup options are shown in the cart, before checkout. From the cart page content (a shipping calculator or the block's shipping section) and the shipping extensions.
- K4 Coupon entry is there but doesn't dominate (a collapsed link, not an open box at the top).
- K5 The block checkout is used (it's faster on mobile and supports express payments); the classic shortcode is weak.
- K6 Express payments (wallets) are offered when a payment extension supports them. From the detected extensions; whether they're switched on needs a person.
- K7 No distractions: the checkout page has no sidebars, popups or links out of the purchase.
- K8 Prices, taxes and totals are clear before the place-order button; no surprise fees at the last step.

### Trust

- T1 Accepted payment methods and a security note near the place-order button.
- T2 Returns or refund policy and terms linked from checkout, and the store's contact details (phone or email) easy to find.
- T3 Delivery or pickup times stated ("Order by 3 pm for pickup tomorrow").
- T4 A real business identity: the store's address from its settings shown in the footer or contact page.

### Cart

- C1 The cart shows product images, names, quantities that can be changed and a clear "Proceed to checkout" button.
- C2 Cross-sells only where they fit; not above the checkout button.
- C3 An empty cart leads back to the shop or popular categories.

## What can change through the plugin

| Change | How |
|---|---|
| Product data that shows in the cart and at checkout (names, images, short descriptions) | Product pages process |
| Pages the checkout links to (returns, terms, contact details on the contact page), when they are built with core blocks or a supported builder | The page's own editor, as the shared steps say |

The cart and checkout pages themselves can't be changed through the plugin today. The block-editor queue saves a page's whole content and finalizes core blocks only, so any page that holds a WooCommerce block (the cart or checkout block) is refused, even for a paragraph added above it. Don't queue a change to these pages: write each agreed change for a person in the block editor, with exact steps (where to click, the text, the link), and offer to read the page back afterwards to check it.

## For a person in WooCommerce settings

Guest checkout and account creation, payment methods and express payments, shipping zones, costs and classes, tax, coupons, emails, and checkout field settings the block doesn't expose. Write each change in plain words and, when it costs or changes money (a shipping rate, a coupon, a fee), in money terms in the store's currency.

## Review layout

```markdown
# Checkout review: <store name>

Date: <YYYY-MM-DD> · Checkout: block | classic · Evidence: cart and checkout page content, store setup, extensions

## Summary
Three sentences: what is most likely to stop people paying, and what to change first.

## Results
| Item | Result | Evidence |
|---|---|---|

## Changes ranked
| # | Change | Expected effect | Effort | I can change / For a person |
|---|---|---|---|---|

## Needs a person
Settings to check or change in WooCommerce, and a test order to place on a phone.

## Changed
Filled in after changes: what, where, queued or applied, how it was checked.
```
