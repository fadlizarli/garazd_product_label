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


Menambah Custom Label
=====================

Untuk menambah ukuran label baru, ada 3 langkah: definisikan paper format,
buat report action, dan buat template QWeb.

Langkah 1: Definisikan Paper Format
------------------------------------

Tambahkan record ``report.paperformat`` di ``report/product_label_reports.xml``:

.. code-block:: xml

    <record id="paperformat_label_WIDTHxHEIGHT" model="report.paperformat">
        <field name="name">Label WIDTHxHEIGHT mm</field>
        <field name="format">custom</field>
        <field name="page_height">HEIGHT</field>  <!-- tinggi label dalam mm -->
        <field name="page_width">WIDTH</field>    <!-- lebar label dalam mm -->
        <field name="orientation">Portrait</field>
        <field name="margin_top">0</field>
        <field name="margin_bottom">0</field>
        <field name="margin_left">0</field>
        <field name="margin_right">0</field>
        <field name="header_line" eval="False"/>
        <field name="header_spacing">0</field>
        <field name="disable_shrinking" eval="True"/>
        <field name="dpi">96</field>
        <field name="default" eval="False"/>
    </record>

.. note::

    Gunakan ``margin_top=0`` agar konten tidak overflow. Ukuran konten
    dalam pixel dihitung dengan rumus: ``mm × 96 / 25.4``.
    Contoh: 40mm = 151px, 60mm = 226px.

Langkah 2: Buat Report Action
------------------------------

Tambahkan record ``ir.actions.report`` di file yang sama, tepat setelah
paper format di atas:

.. code-block:: xml

    <record id="action_report_product_label_WIDTHxHEIGHT" model="ir.actions.report">
        <field name="name">Product Labels WIDTHxHEIGHT mm</field>
        <field name="model">print.product.label.line</field>
        <field name="report_type">qweb-pdf</field>
        <field name="paperformat_id" ref="paperformat_label_WIDTHxHEIGHT"/>
        <field name="report_name">garazd_product_label.report_product_label_WIDTHxHEIGHT_template</field>
        <field name="report_file">garazd_product_label.report_product_label_WIDTHxHEIGHT_template</field>
        <field name="print_report_name">'Product Labels WIDTHxHEIGHT mm'</field>
    </record>

.. note::

    Label ini akan otomatis muncul di wizard print karena domain filter
    wizard mencari semua ``ir.actions.report`` dengan
    ``model = 'print.product.label.line'``.

Langkah 3: Buat Template QWeb
------------------------------

Tambahkan template di ``report/product_label_templates.xml``:

.. code-block:: xml

    <template id="report_product_label_WIDTHxHEIGHT_template">
        <t t-call="web.html_container">
            <t t-call="web.basic_layout">
                <t t-foreach="docs" t-as="label">
                    <t t-set="qty" t-value="1"/>
                    <t t-if="label.qty" t-set="qty" t-value="label.qty"/>
                    <t t-foreach="list(range(qty))" t-as="index_qty">
                        <div class="page" style="page-break-after: always;">
                            <!-- Sesuaikan dimensi px dengan ukuran label -->
                            <!-- HEIGHT mm × 96/25.4 = Hpx, WIDTH mm × 96/25.4 = Wpx -->
                            <div style="height: HEIGHTpx !important; width: WIDTHpx !important;">
                                <table class="table" t-att-style="'height: 100%; border: {};'.format('%dpx solid #777;' % label.wizard_id.border_width if label.wizard_id.border_width else '0')">
                                    <tbody style="border: 0;">
                                        <tr style="border: 0;">
                                            <td style="padding: 4px; margin: 0; border: 0;">

                                                <!-- Nama Produk -->
                                                <div style="font-size: 12px; font-weight: bold;">
                                                    <span t-field="label.product_id.name"/>
                                                </div>

                                                <!-- Harga -->
                                                <div style="font-size: 20px; font-weight: bold;">
                                                    <span t-if="label.product_id.currency_id.position == 'before'"
                                                          t-field="label.product_id.currency_id.symbol"/>
                                                    <span t-esc="'{:,.0f}'.format(label.product_id.lst_price).replace(',', '.')"/>
                                                    <span t-if="label.product_id.currency_id.position == 'after'"
                                                          t-field="label.product_id.currency_id.symbol"/>
                                                </div>

                                                <!-- Kode Internal -->
                                                <div t-if="label.product_id.default_code" style="font-size: 11px;">
                                                    <span t-field="label.product_id.default_code"/>
                                                </div>

                                                <!-- Barcode -->
                                                <t t-if="label.product_id.barcode">
                                                    <div t-out="label.product_id.barcode"
                                                         t-options="{'widget': 'barcode', 'quiet': 0, 'symbology': 'auto',
                                                                     'img_style': 'overflow: hidden; width: 100%; height: 2rem;',
                                                                     'humanreadable': label.wizard_id.humanreadable}"/>
                                                </t>

                                            </td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>
                        </div>
                    </t>
                </t>
            </t>
        </t>
    </template>

Variabel yang tersedia di template:

+------------------------------------------+----------------------------------+
| Variabel                                 | Keterangan                       |
+==========================================+==================================+
| ``label.product_id.name``                | Nama produk                      |
+------------------------------------------+----------------------------------+
| ``label.product_id.lst_price``           | Harga jual                       |
+------------------------------------------+----------------------------------+
| ``label.product_id.default_code``        | Kode internal (SKU)              |
+------------------------------------------+----------------------------------+
| ``label.product_id.barcode``             | Barcode produk                   |
+------------------------------------------+----------------------------------+
| ``label.product_id.currency_id``         | Mata uang (symbol, position)     |
+------------------------------------------+----------------------------------+
| ``label.wizard_id.humanreadable``        | Tampilkan angka barcode          |
+------------------------------------------+----------------------------------+
| ``label.wizard_id.border_width``         | Lebar border label (px)          |
+------------------------------------------+----------------------------------+
| ``label.qty``                            | Jumlah label yang dicetak        |
+------------------------------------------+----------------------------------+

Langkah 4: Upgrade Module
--------------------------

Setelah menyimpan file XML, upgrade module di Odoo agar perubahan
tersimpan ke database:

.. code-block::

    Settings → Apps → Custom Product Labels → Upgrade

Label baru akan langsung muncul di wizard print tanpa perlu konfigurasi
tambahan.

Contoh Konversi Ukuran
----------------------

+----------+----------+
| mm       | px (96dpi)|
+==========+==========+
| 25 mm    | 94 px    |
+----------+----------+
| 38 mm    | 143 px   |
+----------+----------+
| 40 mm    | 151 px   |
+----------+----------+
| 50 mm    | 189 px   |
+----------+----------+
| 60 mm    | 227 px   |
+----------+----------+
| 66 mm    | 249 px   |
+----------+----------+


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
