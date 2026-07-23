# ARC/OBJECT

A complete editorial storefront built around an interactive orbital product wheel.

## Signature interaction

- Continuous auto-rotating product orbit
- Mouse/touch drag
- Trackpad and mouse-wheel rotation
- Previous/next controls
- Depth, scale, opacity and z-index mapped to orbital position
- Active product metadata and CTA stay synchronized with the wheel
- Responsive radius and touch behavior

## Store flows

- Home, full shop and category routes
- Search panel, inline search, category filters, price sorting and empty state
- Product gallery, variants, specifications and related objects
- Persistent bag and wishlist
- Quantity controls and totals
- Distraction-free three-step demo checkout
- Order confirmation and cart reset
- Journal, article, studio, account and custom 404
- Responsive navigation and newsletter interaction

## Routes

`/`, `/shop`, `/shop/:category`, `/object/:id`, `/cart`, `/wishlist`, `/checkout`, `/order-complete`, `/journal`, `/journal/:id`, `/studio`, `/account`

## Build policy

Production builds run only in Vercel. The source server must remain free of `node_modules`, `dist` and local production-build artifacts.
