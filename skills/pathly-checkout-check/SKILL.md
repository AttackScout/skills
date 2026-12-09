---
name: pathly-checkout-check
description: Check that an online shop's checkout path still works (product page, cart, checkout, payment provider) with safe, read-only steps that never place a real order or charge a card. Covers HTTP checks with curl, payment provider scripts and status pages (Stripe, PayPal, Shopify), TLS expiry, Content-Security-Policy blocking the payment form, and a manual walkthrough that stops before paying. Use when the user says "customers cannot pay", "checkout is broken", "orders dropped", "is my payment page up", before a sale like Black Friday, or after a deployment, theme, plugin or payment provider change.
license: MIT
compatibility: Needs curl and internet access. The walkthrough needs a browser. Payment tests need the provider's test mode on a staging site.
metadata:
  author: AttackScout
  version: "1.0.0"
---

# Checkout check, without paying

Goal: find the step where a customer gets stuck, without placing a real order. Rules for the whole skill:

- **Never pay on a production site**, never type a real card number, never submit an order form in production. Stop on the payment page.
- Real payments are tested only on a staging site with the provider's test mode and its published test cards.
- Only check shops the user owns or runs.

Replace the URLs with the user's own: `SHOP=https://shop.example.com`, a product page, the cart page and the checkout page.

## 1. Is each step reachable?

```bash
SHOP=https://shop.example.com
for p in / /product/sample-product /cart /checkout; do
  printf '%-28s %s\n' "$p" "$(curl -s -o /dev/null -L -w '%{http_code} %{time_total}s -> %{url_effective}' "$SHOP$p")"
done
```

Expected: `200` everywhere, in under 2 to 3 seconds. Warning signs:
- `5xx`, or a timeout: the shop or its backend is down;
- `/checkout` redirecting to `/` or to the cart: normal with an empty cart, so judge from the walkthrough (step 4);
- a redirect to a login page when guest checkout should be allowed;
- `403` or a challenge page: a firewall or bot protection may also block real customers from some countries.

Check that the page is the real one, not an error page served with 200:

```bash
curl -sL "$SHOP/cart" | grep -ioE '<title>[^<]*</title>|<h1[^>]*>[^<]*' | head -3   # "Maintenance", "Error", "Not found" in the title or h1 is a failure
```

## 2. Is the payment provider reachable and up?

The checkout often loads the provider's script. Check it, and the provider's status:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://js.stripe.com/v3/              # Stripe.js
curl -s https://status.stripe.com/current                                         # Stripe: "largestatus":"up"
curl -s https://www.paypal-status.com/api/v1/components | head -c 600             # PayPal components
curl -s https://www.shopifystatus.com/api/v2/status.json                          # Shopify
```

Other providers publish a status page (Adyen `status.adyen.com`, Mollie `status.mollie.com`, Square `issquareup.com`): open it in a browser.

## 3. Things that break checkouts silently

```bash
# TLS: an expired certificate stops every payment
echo | openssl s_client -connect shop.example.com:443 -servername shop.example.com 2>/dev/null | openssl x509 -noout -enddate
# CSP: the provider's domains must be allowed in script-src, frame-src and connect-src
curl -sI "$SHOP/checkout" | grep -i content-security-policy | tr ';' '\n' | grep -iE 'script-src|frame-src|connect-src'
# Cache: a cached checkout page serves one customer's session to another, or a stale form token
curl -sI "$SHOP/checkout" | grep -iE 'cache-control|age:|cf-cache-status|x-cache'
```

Cart, checkout and account pages must not be cached by a CDN: `cf-cache-status: HIT` or `x-cache: HIT` on `/checkout` is a bug (expect `DYNAMIC`, `MISS` or `BYPASS` and `Cache-Control: private, no-store`). A cache HIT on a public product or pricing page is normal.

## 4. Manual walkthrough, stopping before payment

Ask the user to do this, or do it in a browser the user controls:

1. Private window, then the same on a phone (most checkout bugs are mobile only).
2. Open a product, add it to the cart, open the cart: the price, the shipping and the total are right.
3. Go to checkout as a guest, fill the address with test data (no real personal data).
4. Choose a shipping method, then reach the payment step: the card field or the provider's button **loads** (an empty frame or a spinner that never ends is the classic bug; check the browser console for CSP or script errors).
5. **Stop.** Do not click Pay. Close the window; the abandoned cart is harmless.

Also check that the order confirmation email works by looking at the last real order in the back office, not by ordering.

## 5. Real payment, on staging only

On a staging copy with the provider in test mode, pay with a published test card (for Stripe `4242 4242 4242 4242`, any future date, any CVC), then a declined card (Stripe `4000 0000 0000 0002`), and check that the order, the stock and the confirmation email are right in both cases. Use the provider's documented test cards, never a real one.

## Report

One line per step: reachable or not, time, evidence (status code, header, console error), suspected cause, fix. Say clearly that no order was placed.

These checks are a snapshot. To have a real browser walk through the checkout every day and alert with a screenshot of the step that breaks, one option is [Pathly](https://pathlyhq.com/en/try-flow?utm_source=skill&utm_campaign=pathly-checkout-check) (try it without an account; the free plan needs no card).
