=== HDWebmobile Gift Cards ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: gift card, digital gift card, store credit, gift voucher, e-gift card
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.4
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Sell digital gift cards redeemed directly via WooCommerce's native coupon field, featuring partial balance tracking, expiry dates, and Block support.

== Description ==

HDWebmobile Gift Cards turns any simple WooCommerce product into a digital gift card. Flag a product as a gift card, and completing an order for it issues a unique, randomly generated code by email -- one code per unit purchased. Customers redeem a code exactly the way they already redeem a discount coupon: by typing it into WooCommerce's own "Have a coupon?" field at checkout. There is no new redemption screen to learn, and it works on both the classic cart/checkout and the Block Checkout.

= Key Features =
* Turn any simple product into a gift card with a single checkbox -- automatically forced virtual, no shipping involved
* Completing an order issues one unique, cryptographically random code per unit purchased, emailed to the purchaser
* Redemption reuses WooCommerce's own native "Apply coupon" field -- works on classic Cart/Checkout and Block Checkout, no custom UI to build or maintain
* Partial redemption: if a cart total is smaller than the gift card's balance, only the amount actually used is deducted, leaving the correct remainder for next time
* Optional expiry, set in days from issuance, checked at redemption time
* "My Gift Cards" section on the customer's My Account dashboard showing remaining balance on any gift card they've purchased
* Admin list of every issued gift card (code, balance, status, purchaser, issued/expiry dates), with search and status filter
* Admin can manually issue a gift card of any amount to any email, for customer-service or refund scenarios
* Zero file-upload surface -- codes are always generated server-side, never accepted as arbitrary input

= Technical & Security Highlights =
* **Secure codes.** Every gift card code is generated on your server with a cryptographically secure random generator.
* **Native redemption.** Codes are redeemed through WooCommerce's own coupon field, with the balance tracked by the plugin.
* **No file uploads anywhere in the plugin.**
* **Block and classic Checkout.** Gift cards are redeemed through WooCommerce's own coupon field, which both the block-based and the classic Cart and Checkout have.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Fixed value only -- a gift card's value is the product's own price; there is no customer-selectable/variable amount at purchase in this version
* No separate recipient-delivery flow -- the code is emailed to the purchaser only, with no "send to a friend's email with a gift message" field; the purchaser can forward the email themselves
* No redemption audit ledger -- only the current balance is stored, not a history of every order that redeemed against a code

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-gift-cards/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-gift-cards/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-gift-cards` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > Gift Cards Settings** to optionally set a default expiry period.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Gift cards are redeemed through WooCommerce's own coupon field, which both the block-based and the classic Cart and Checkout have.

= Will it work with my theme? =
Gift cards are normal WooCommerce products and codes are entered in the standard coupon field, so it works with classic and block themes.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Create a gift card product =
Create (or edit) a simple product, check "This is a gift card" in the General tab of Product Data (Screenshot 1), and set its price -- that price becomes the gift card's value. Save; the product is automatically set to virtual.

= 2. A customer buys it =
When an order containing a gift-card product is marked Completed, this plugin issues one code per unit purchased and emails each one to the purchaser (Screenshot 2).

= 3. The code is redeemed like any coupon =
At checkout, the recipient enters the code in the "Have a coupon?" field (Screenshot 3) -- no separate gift-card field, no new page to learn.

= 4. Balances update automatically =
When the redeeming order completes, the gift card's balance is reduced by exactly the amount that order actually used. A card with balance remaining can be reused on a later order.

= 5. Manage gift cards from the admin =
Go to **WooCommerce > Gift Cards** (Screenshot 4) to search issued codes, filter by status, or manually issue a new gift card to any email address.

== Screenshots ==

1. The "This is a gift card" checkbox on the Product Data General tab.
2. The gift-card delivery email, showing the code and balance.
3. Redeeming a code through WooCommerce's own "Have a coupon?" field at checkout.
4. The admin Gift Cards list, with the manual-issue form expanded.

== Changelog ==

= 1.0.4 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: gift-card product checkbox, code issuance on order completion, redemption via WooCommerce's native coupon field, partial-balance tracking, optional expiry, My Account gift-card list, admin list table and manual issuance.
