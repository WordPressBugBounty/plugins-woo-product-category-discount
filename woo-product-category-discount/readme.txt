=== Simple Discount Rules for Woocommerce ===
Contributors: vidishp, quanticedge
Tags: discount rules, category discount, discount, woocommerce discount, bulk discount
Requires at least: 3.0.1
Tested up to: 7.0
Stable tag: trunk
Donate link: https://ko-fi.com/vidish
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Simple Discount Rules for Woocommerce allows administrator to add and remove discount to products based on Category.

== Description ==

"Simple Discount Rules for Woocommerce" enables administrator to apply discount on wide range of rules. Just few clicks & discount is applied. (Even to thousands of products)..!! 

<strong>Key features:</strong>
<ul>
<li>Storewide promotion ( <a href="https://youtu.be/fe2oEbjYUng" target="_blank">Check demo </a> )</li>
<li>Apply discounts based on Categories, tags, and more. ( <a href="https://youtu.be/NAR8CfyyVCg" target="_blank">Check demo </a> )</li>
<li>Cart based discounts ( <a href="https://youtu.be/9G1ntT5CWso" target="_blank">Check demo </a> )</li>
<li>Quantity based discounts ( <a href="https://youtu.be/Jw_fkIaJE4w" target="_blank">Check demo </a> )</li>
<li>Free gift for promotions</li>
</ul>

Don't believe it? Try it out here, its free..!!

Need more details on features? <a href="https://www.wooextend.com/how-to-apply-category-discount-for-woocommerce/">Review here</a>

<strong>Need a custom feature? Ask us here<a href="https://www.wooextend.com/woocommerce-expert/" target="_blank">WooExtend</a></strong>

Thank you for <a href="https://www.facebook.com/wooextend/reviews">LOVING this plugin..!!</a>

<strong>More plugins by WooExtend:</strong>
<ul>
<li><strong><a href="https://wordpress.org/plugins/build-your-own-basket-for-woocommerce">Build Your Own Basket for Woocommerce</a></strong></li>
<li><strong><a href="https://wordpress.org/plugins/woo-bulk-order/">Bulk Order for Woocommerce</a></strong></li>
<li><strong><a href="https://wordpress.org/plugins/woo-combo-offers/">Woocommerce Combo Offers</a></strong></li>
<li><strong><a href="https://wordpress.org/plugins/first-order-discount-woocommerce/">First Order Discount</a></strong></li>
<li><strong><a href="https://wordpress.org/plugins/woo-custom-fee/">Custom Fee</a></strong></li>
</ul>


== Installation ==

1. Upload `woo-product-category-discount.php` to the `/wp-content/plugins/` directory
2. Activate the plugin through the 'Plugins' menu in WordPresss

== Frequently Asked Questions ==

= What does the status column mean? = 

If the discount applied has status "inactive", then it will not be active discount.

= How can I add multiple conditions? =

You can add multiple conditions by clicking on "Add Condition" button. Also you can specify whether you want "All" conditions to be met or "ANY".

= How can I remove the database while uninstalling the plugin? =

Please add the following line in wp-config.php before uninstalling the plugin:
define( 'WPCD_REMOVE_TABLES', true );

== Screenshots ==

1. Admin interface where you can locate the plugin in menu.
2. Step 1 to add new discount.
3. Step 2 to add new discount.
4. Final step to add new discount.
5. When discount is applied, the wait icon turn into success notification icon.

== Changelog ==

= 5.20 =
* Security: Fixed a Cross-Site Request Forgery (CSRF) vulnerability by validating discount IDs before passing them to React scripts and safely encoding them in REST API request URLs.

= 5.19 =
* Security: Fixed a potential SQL injection vulnerability in the discount list table's 'orderby' parameter.

= 5.18 =
* Fixed an issue preventing Discount schedules from being set to today's date.

= 5.17 =
* Added compatibility with the "Simple Discount Badge for WooCommerce" premium addon.

= 5.16 =
* Fixed an ALTER TABLE query failure.
* Fixed discount percentages exceeding the allowed range.
* Fixed frontend errors when no cart-based discount is active.

= 5.15 =
* Fixed an installation query execution issue.

= 5.14 =
* Updated the activation table creation query to resolve issues when creating new rules.

= 5.13 =
* Added a UI indicator for automatic discount status updates when using cron-based discounts.
* Updated the note for discount time.
* Updated scheduled discount handling to use scheduling instead of AJAX when a scheduled discount is deactivated.

= 5.12 =
* Fixed an issue with product search not working properly in the admin area for free product giveaways.

= 5.11 =
* Added the process termination option.
* Fixed an issue causing a blank screen in Chrome when translations are enabled.
* Fixed an issue causing a blank screen when plain permalinks are used.

= 5.10 =
* Fixed an issue preventing table columns from being added for some users.

= 5.9 =
* Fixed a table deletion error during uninstall.

= 5.8 =
* Added a notice when cron is not active on the site.
* Added an active/deactive toggle to the discount listing.
* Added an option to process discounts via AJAX instead of cron.
* Updated the listing page to display taxonomy details and last activity.
* Updated discount deletion behavior to prevent deletion while a discount is active.

= 5.7 =
* Added a WordPress version requirement.
* Fixed a blank page issue on the settings page.

= 5.6 =
* Added settings links to the plugins page.
* Updated the text domain for translations.
* Updated translation loading to remove manual loading.
* Fixed a fatal error that occurred when no price was set.

= 5.5 =
* Added the QuanticEdge main menu and integrated the plugin into it.
* Fixed an issue where the discount scheduler was not removed for discounts created in previous versions.

= 5.4 =
* Added the highest applicable discount to products.
* Added automatic application of other eligible discounts to products.
* Updated discount management to prevent editing and deletion while a discount is in progress.
* Fixed a discount removal issue.

= 5.3 =
* Added a check before deleting database tables.
* Added WPML compatibility.
* Added a check to create plugin tables if they were not created during activation.
* Updated discount calculation to use the regular price instead of an already discounted price.
* Fixed a quantity-based discount issue.

= 5.2 =
* Fixed a filename issue.

= 5.1 =
* Updated the menu name.

= 5.0 =
* Added advanced features in a major release.

= 4.14 =
* Added Shop Manager access to the discount page.

= 4.13 =
* Added capability checks for AJAX requests.

= 4.12 =
* Added capability checks.

= 4.11 =
* Added nonce verification for admin requests.

= 4.10 =
* Fixed a fatal error affecting some product variations.

= 4.7 =
* Fixed an issue where the regular price was set as the sale price when removing a discount in certain scenarios.

= 4.6 =
* Fixed floatval handling.

= 4.5 =
* Updated the code to meet coding standards.

= 4.4 =
* Fixed a "headers already sent" warning.

= 4.3 =
* Fixed a warning.

= 4.2 =
* Fixed a conflict with WooCommerce SKU fields.

= 4.1 =
* Fixed an error affecting first-time users.

= 4.0 =
* Updated discount editing behavior to disable discount amount and type editing while a sale is ongoing.
* Fixed a query that could sometimes prevent discounts from being applied.

= 3.3 =
* Fixed an issue where product discounts were not completely removed from previously discounted items when a discount was turned off using the plugin.

= 3.2 =
* Fixed link issues.

= 3.1 =
* Added compatibility with WordPress 5.4.
* Added compatibility with WooCommerce 4.1.

= 3.0 =
* Added category-based percentage discounts.

= 2.8 =
* Updated the Pro version to version 3.3.

= 2.7 =
* Added compatibility with WooCommerce 3.4.

= 2.6 =
* Added a thank-you note.

= 2.5 =
* Fixed an issue with empty product instances retrieved from the database that could interrupt processing.

= 2.4 =
* Added a condition to improve consistency.

= 2.3 =
* Added support for WooCommerce 3.x.

= 2.2 =
* Fixed issues with updating discounts.

= 2.1 =
* Added AJAX-based discount application for improved performance with larger systems.
* Updated discount saving to remove the button-based "Save" functionality. Discounts are now updated for each category as soon as it is updated.

= 1.1 =
* Fixed discount application for products assigned to multiple categories. The highest applicable discount is applied to the product.

= 1.0 =
* Initial release of plugin.

== Upgrade Notice ==
