* User Guides
  * Requirements
  * Install
  * Configuration
  * Deploy / Updates
  * Core Concepts
  * Products
    * Simple vs. Kits
  * Vendors
  * Channels vs. Integrations
  * Warehouses
  * Inventory Management
  * Listing Management
    * Listing Templates
  * Order Management
  * Dynamic Pricing
  * Tags
  * Reports
  * Data Feeds
* Developer Guides
  * Requirements
  * Install
  * Configuration
  * Core Concepts
  * [[Command, Query, & Event Buses|CQRS]]
  * [[Events|Events]]
  * [[Testing|Developer: Testing]]
  * [[Translations|Developer: Translations]]
  * Templates (Twig)
  * [[Creating a Bundle|Developer Guide: Creating a Bundle]]
* [[Bundles|Bundles]]
  * [[Shopify|Bundle: Shopify]]
  * [[eBay|Bundle: eBay]]
  * [[Amazon|Bundle: Amazon]]
  * [[Woocommerce|Bundle: Woocommerce]]
  * [[Magento|Bundle: Magento]]
* [[RFCs|RFCs]]

---

* Commerce Kitty should be broken up into various components/bundles. For example, there should be an "EbayBundle" that provides all the functionality for ebay stuff. The idea behind this is to allow these to be swapped out and making it easy for other devs to add functionality.
* Commerce Kitty OSE should stay as close to Symfony's latest stable release as possible.
* Logic in Models, everything uses an interface. Entities are just used for mapping