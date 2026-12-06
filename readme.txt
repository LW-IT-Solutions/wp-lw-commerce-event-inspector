=== LW Commerce Event Inspector ===
Contributors: lwitsolutions
Tags: woocommerce, google analytics, ga4, ecommerce tracking, datalayer
Requires at least: 6.5
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 0.4.0
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Check the GA4 e-commerce events of your WooCommerce shop against the real orders, cart and products.

== Description ==

A paid WooCommerce order does not prove that the purchase event for Google Analytics 4 was pushed, that it was pushed
once, or that it carried the right order number, amount and products. Such errors make the revenue in analytics reports
differ from the shop.

LW Commerce Event Inspector reads the GA4 e-commerce events that tracking plugins and tags push to the dataLayer or send
with gtag(), and compares them with WooCommerce:

* **Purchase check (optional):** on the order confirmation page, a small script reads the events and sends them to this site, where they are stored with the order. WooCommerce > Event Inspector lists the orders placed since recording was switched on (the latest 100) and the orders with stored observations (the latest 100): purchase event present or missing, pushed more than once, transaction_id against the order number, currency, value and items. For value, the report names which reading of the order total matched: with tax and shipping, without shipping, without tax, or without both. A purchase event on a failed, cancelled or pending (payment not completed) order is flagged as well; no purchase event on such an order counts as correct.
* **Inspector panel:** for logged-in shop managers who switch it on, a panel in the shop lists every e-commerce event as it happens, from view_item to purchase, with checks against the GA4 rules and against the product, cart or order on the page: item IDs matched to SKU, product ID or variation ID, prices with or without tax, quantities and totals.
* **Order screen:** the result of each order also appears in a box on the order screen.

Works with events in the GA4 format that are pushed to a dataLayer array or sent with gtag(), for example by GTM4WP,
Google Analytics for WooCommerce, PixelYourSite or code in a theme (see Limits). Events in the older Universal Analytics format are recognised and flagged.

= Privacy =

Recording is off until it is switched on. When it is on, the order confirmation page sends the events it found to this
site only, once per page view. Stored with the order, per view of the confirmation page: the time, whether a logged-in
shop manager viewed it, and for each e-commerce event its name and format, where it was found (gtag or the name of the
dataLayer array), transaction ID, value (also as sent), currency and the number, IDs, names, prices and quantities of
the items; with it a copy of the order data used for the comparison: order ID and number, status, currency, the item
IDs (SKU, product and variation ID), names, quantities and prices, and the totals. No cookies are set, no customer data
is read from the events, and nothing is sent to other services. The inspector panel keeps the entries of the previous
page in the session storage of the shop manager's browser tab. A suggested text for the privacy policy is added to the
privacy policy guide. Uninstalling removes the settings and all stored observations.

The confirmation page sends to the REST route cevi/v1/observe of this site. The route needs no login, because customers
are usually not logged in. It accepts data only while recording is on, only for an order whose order key matches (the
key is known only to that order's confirmation page), only for two days after the order was placed and at most five
times per order. Customers' requests carry no cookies; a logged-in shop manager's request carries the login with a
REST nonce, so that the report can mark views by shop managers.

= Limits =

* The plugin sees what the page pushes, not whether Google Analytics received it. Ad blockers or missing consent can still stop the request, and events sent only from the server are not visible.
* Read are window.dataLayer, other arrays whose name starts with dataLayer (PixelYourSite uses dataLayerPYS) and names that a Tag Manager or gtag.js loader on the page sets with l=. Events kept elsewhere are not visible.
* Orders whose confirmation page is not viewed while recording is on, such as orders created in the admin, are listed as not observed. Observations are accepted for two days after an order is placed, and at most five per order.
* The report lists at most the latest 100 orders placed since recording was switched on and the latest 100 orders with stored observations.
* Per event, the first 100 items are stored and compared; for larger orders the report says so instead of listing the rest as missing.

== External services ==

This plugin does not connect to any external service. The order confirmation page sends the events only to the REST
route of this site described above.

== Installation ==

1. Install and activate WooCommerce, then this plugin.
2. Open WooCommerce > Event Inspector, switch on the purchase check and, if wanted, the inspector panel for your account.
3. Place a test order or wait for the next orders; the report lists them with their results.

= How to use =

1. Open WooCommerce > Event Inspector. In the "Settings" box at the bottom, switch on "Check purchase events on the
   order confirmation page" and click "Save settings". The report lists orders from then on.
2. Place a test order, or wait for customers' orders. Each time a customer sees the order confirmation, the events on
   that page are stored with the order.
3. The report shows a result per order: "Matching" (the purchase event matches the order), "With notes" (it matches,
   with remarks such as a value without shipping), "Not matching" (for example a wrong transaction_id, value, currency
   or items, or the event was pushed twice), "Without purchase event" (the confirmation page was viewed, but no purchase
   event was found) and "Not observed" (nobody viewed the confirmation page while recording was on).
4. Click a tile, an arc of the ring or a day of "Orders per day" to filter the list under "All orders"; type / to
   search. Each order lists its checks, and "Event and order side by side" shows the purchase event next to the order.
   "Copy problems as text" copies the problems and notes of the listed orders.
5. The same result appears in the "GA4 purchase event" box on the order screen.
6. To check product, cart and checkout pages, switch on "Show the inspector panel in the shop for my account" and save.
   While you are logged in, a panel titled "Event Inspector" appears at the bottom right of each shop page; click its
   title bar to open or close it. Only your account sees it.

== Frequently Asked Questions ==

= Why is the inspector panel empty while I am logged in? =

Many tracking plugins skip logged-in shop managers or administrators. Check the tracking plugin's settings, or use a
private window with a customer account and look at the order report instead.

= Does the check slow down the shop? =

The script loads only on the order confirmation page while recording is on, and for shop managers who switch on the
panel. It sends one small request per confirmation page.

= What does "not observed" mean? =

Nobody viewed the order confirmation page while recording was on, so there was nothing to check. This is normal for
orders created in the admin or by payment providers that do not return the customer to the shop.

== Screenshots ==

1. WooCommerce > Event Inspector: each order with its purchase checks, from a match to a value sent as text, a missing items list, the older Universal Analytics format, an order key used as transaction_id, and an event that only a separate array (dataLayerPYS) received.
2. The inspector panel on an order confirmation page: the purchase event compared with the order, item by item.

== Changelog ==

= 0.4.0 =
* Renamed to LW Commerce Event Inspector (slug and text domain lw-commerce-event-inspector).
* Uninstalling cleans every site of a multisite network.
* Readme: precise wording about paid orders, pending orders and supported sources, a "How to use" section and a note on external services.

= 0.3.2 =
* Report: in the status ring, "Without purchase event" is hatched like in the legend and the bars of each day.
* Report: date and time of an order and of the recording start no longer break between the time and "am"/"pm".
* Checks start with a capital letter and keep the parameter name as it is, for example "The transaction_id 1234 matches the order."
* Inspector panel: on a product without variations it says "Compared with this product."

= 0.3.1 =
* Report: the explanation under "Purchase value compared with the order total" is a complete sentence.

= 0.3.0 =
* Report: a status ring with the share of matching orders next to the result tiles; its arcs filter the order list like the tiles and explain themselves on hover and keyboard focus.
* New chart "Orders per day" for the last 14 days, stacked by result; selecting a day shows its orders.
* Order list: search with highlighted hits (press "/" to search), combinable with the result and day filters.
* Each observed order can show the purchase event and the order side by side, with differing fields marked.
* "Copy problems as text" copies the problems and notes of the listed orders, for example for a ticket.
* Numbers count up and bars grow once when the report opens; with reduced motion everything appears at once.
* No change to what is read, stored or sent.

= 0.2.0 =
* Report: a status badge for recording, tiles with the number of orders per result that filter the order list, and a bar with the share of each result.
* New chart: the value of the purchase event compared with the order total for each observed order, also in the box on the order screen.
* Order list: results with icons, problems listed first in the checks, and a stacked layout with labels on phones.
* Settings as switches, the stored data under "What is stored", clearer empty states and the limits in their own box.
* Inspector panel in the shop: dark colours when the device uses a dark theme, a visible keyboard focus and an open/closed arrow.
* No change to what is read, stored or sent.

= 0.1.1 =
* The observation endpoint checks recording, order, order key and order age in its permission check and declares its parameters, which are validated and sanitized where they are read.
* Views by shop managers are recognised from their login instead of a value sent by the page.
* Readme, settings and privacy texts list exactly what is stored and that the report shows at most the latest 100 orders.
* Uninstalling also removes the short-lived "settings saved" notices.

= 0.1.0 =
* First version: purchase check on the order confirmation page with order report and order screen box, inspector panel for shop managers.
