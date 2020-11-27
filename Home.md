* User Guides (WIP)
  * Concepts
    * Products
    * Connectors / Integrations
* Developer Guides (WIP)
  * Events & Message Bus
  * Testing
  * Translations
  * Templates (Twig)
  * GUIDE: Creating a Bundle
* Official Bundles (WIP)
  * Ebay
  * Amazon
  * Woocommerce
  * Magento
* RFCs

---

* Commerce Kitty should be broken up into various components/bundles. For example, there should be an "EbayBundle" that provides all the functionality for ebay stuff. The idea behind this is to allow these to be swapped out and making it easy for other devs to add functionality.
* Commerce Kitty OSE should stay as close to Symfony's latest release as possible.
* Logic in Models, everything uses an interface. Entities are just used for mapping