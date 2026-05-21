=====================
Custom Product Labels
=====================

.. |badge1| image:: https://img.shields.io/badge/maturity-Production-green.png
    :alt: Production
.. |badge2| image:: https://img.shields.io/badge/licence-LGPL--3-purple.png
    :target: https://www.gnu.org/licenses/lgpl-3.0.html
    :alt: License: LGPL-3
.. |badge3| image:: https://img.shields.io/badge/demo-Try%20me-FEA621.png
    :target: https://garazd.biz/r/Qwv
    :alt: Try me on a Demo Instance
.. |badge4| image:: https://img.shields.io/badge/link-Garazd%20Apps-154577.png
    :target: https://garazd.biz/shop/custom-product-labels-2
    :alt: Get the app on Garazd Apps store


|badge1| |badge2| |badge3| |badge4|


Print custom product labels with barcode | Barcode Product Label


**Table of contents**

.. contents::
   :local:


Features
========

* Print product labels with barcode directly from Odoo
* Multiple built-in label sizes (see below)
* Configurable label quantity per product
* Optional border on labels
* Human-readable barcode option
* Custom label template support
* User-level default label setting


Label Sizes
===========

+---------------------+------------------+-------------------------------+
| Label               | Size             | Notes                         |
+=====================+==================+===============================+
| 57x35 mm (A4)       | 57 x 35 mm       | 21 labels per A4 page         |
+---------------------+------------------+-------------------------------+
| 50x38 mm            | 50 x 38 mm       | Single label per page         |
+---------------------+------------------+-------------------------------+
| 66x25 mm            | 66 x 25 mm       | Single label per page         |
|                     | (1" x 2-5/8")    |                               |
+---------------------+------------------+-------------------------------+
| 60x40 mm            | 60 x 40 mm       | Includes price & kode_modal   |
+---------------------+------------------+-------------------------------+
| 60x40 mm (No Price) | 60 x 40 mm       | Without price, kode_modal     |
+---------------------+------------------+-------------------------------+
| Custom Template     | Configurable     | Use your own QWeb template    |
+---------------------+------------------+-------------------------------+

Each label displays:

* Product name
* Price (except No Price variant)
* Internal reference (default_code)
* Kode modal (custom field, 60x40mm only)
* Barcode


Custom Fields
=============

This module adds the following custom field to ``product.product``:

* **kode_modal** — used on 60x40mm label templates to display the capital/cost code alongside the internal reference.


Configuration
=============

#. Go to **Settings → Technical → Product Labels**
#. Set the default label size per user or globally
#. Open the print wizard from the product list or form view
#. Select products, set quantity, and choose label size


Changelog
=========

`17.0.1.5.1` (local)
---------------------

* Add 60x40 mm and 60x40 mm (No Price) label templates with ``kode_modal`` field
* Fix blank page after each label on 60x40mm templates (``margin_top`` overflow)

`17.0.1.5.1`
-------------

* Improve the settings view.
* Add a user setting to set the default label.

`17.0.1.5.0`
-------------

* Add new product label template 66x25 mm.
* Add the possibility to print labels from pricelists.
* Improve the print wizard view.

`17.0.1.4.0`
-------------

* Add the possibility to print labels from pricelists.
* Improve the print wizard form view.

`17.0.1.3.3`
-------------

* Refactor the configuration settings view for the product label section.

`17.0.1.3.0`
-------------

* Add a new model to specify label types.
* Add the blank product for technical purposes.
* Add the "Custom Value" field for print lines to use in label templates.

`17.0.1.0.0`
-------------

* Migration from 16.0.


Credits
=======

Authors
~~~~~~~

* Garazd Creation

Maintainers
~~~~~~~~~~~

This module is maintained by the Garazd Creation.

.. image:: https://garazd.biz/logo.png
   :alt: Garazd Creation
   :target: https://garazd.biz

Our mission is to create convenient and effective business solutions
based on the Odoo ERP system in the areas in which we have the maximum
expertise, such as: eCommerce, marketing, SEO, integration with
marketplaces and analytic systems, product label printing and designing.

To solve these tasks, we create modules that complement each other,
extend the functionality of Odoo and improve the usability of the system.
Our solutions come with detailed documentation and additional materials
for easy use.
