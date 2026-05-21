# Custom Product Labels

[![Production](https://img.shields.io/badge/maturity-Production-green.png)](https://garazd.biz)
[![License: LGPL-3](https://img.shields.io/badge/licence-LGPL--3-purple.png)](https://www.gnu.org/licenses/lgpl-3.0.html)
[![Try me](https://img.shields.io/badge/demo-Try%20me-FEA621.png)](https://garazd.biz/r/Qwv)
[![Garazd Apps](https://img.shields.io/badge/link-Garazd%20Apps-154577.png)](https://garazd.biz/shop/custom-product-labels-2)

> Print custom product labels with barcode | Barcode Product Label — Odoo 17.0

---

## Daftar Isi

- [Fitur](#fitur)
- [Ukuran Label](#ukuran-label)
- [Custom Fields](#custom-fields)
- [Konfigurasi](#konfigurasi)
- [Menambah Custom Label](#menambah-custom-label)
- [Changelog](#changelog)
- [Credits](#credits)

---

## Fitur

- Cetak label produk dengan barcode langsung dari Odoo
- Pilihan ukuran label yang beragam (lihat tabel di bawah)
- Atur jumlah label per produk
- Opsi border pada label
- Barcode human-readable (angka tampil di bawah barcode)
- Dukungan template label kustom
- Pengaturan label default per pengguna

---

## Ukuran Label

| Label | Ukuran | Keterangan |
|---|---|---|
| 57x35 mm (A4) | 57 × 35 mm | 21 label per halaman A4 |
| 50x38 mm | 50 × 38 mm | 1 label per halaman |
| 66x25 mm | 66 × 25 mm | 1 label per halaman (1" × 2-5/8") |
| 60x40 mm | 60 × 40 mm | Dengan harga & kode modal |
| 60x40 mm (No Price) | 60 × 40 mm | Tanpa harga, dengan kode modal |
| Custom Template | Bebas | Gunakan template QWeb sendiri |

Setiap label menampilkan:
- Nama produk
- Harga (kecuali varian No Price)
- Kode internal (`default_code`)
- Kode modal *(khusus 60x40mm)*
- Barcode

---

## Custom Fields

Field berikut ditambahkan ke model `product.product`:

| Field | Keterangan |
|---|---|
| `kode_modal` | Kode modal/harga beli, ditampilkan di label 60x40mm |

---

## Konfigurasi

1. Buka **Settings → Technical → Product Labels**
2. Atur ukuran label default per pengguna atau secara global
3. Buka wizard print dari list atau form produk
4. Pilih produk, atur jumlah, dan pilih ukuran label
5. Klik **Print**

---

## Menambah Custom Label

Untuk menambah ukuran label baru, ikuti 4 langkah berikut.

### Langkah 1 — Definisikan Paper Format

Tambahkan record `report.paperformat` di `report/product_label_reports.xml`:

```xml
<record id="paperformat_label_WIDTHxHEIGHT" model="report.paperformat">
    <field name="name">Label WIDTHxHEIGHT mm</field>
    <field name="format">custom</field>
    <field name="page_height">HEIGHT</field>   <!-- tinggi label dalam mm -->
    <field name="page_width">WIDTH</field>     <!-- lebar label dalam mm -->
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
```

> **Penting:** Gunakan `margin_top=0` agar konten tidak overflow ke halaman kosong berikutnya.
> Rumus konversi ukuran: **`px = mm × 96 / 25.4`**
>
> | mm | px |
> |---|---|
> | 25 mm | 94 px |
> | 38 mm | 143 px |
> | 40 mm | 151 px |
> | 50 mm | 189 px |
> | 60 mm | 227 px |
> | 66 mm | 249 px |

---

### Langkah 2 — Buat Report Action

Tambahkan record `ir.actions.report` di file yang sama, tepat setelah paper format:

```xml
<record id="action_report_product_label_WIDTHxHEIGHT" model="ir.actions.report">
    <field name="name">Product Labels WIDTHxHEIGHT mm</field>
    <field name="model">print.product.label.line</field>
    <field name="report_type">qweb-pdf</field>
    <field name="paperformat_id" ref="paperformat_label_WIDTHxHEIGHT"/>
    <field name="report_name">garazd_product_label.report_product_label_WIDTHxHEIGHT_template</field>
    <field name="report_file">garazd_product_label.report_product_label_WIDTHxHEIGHT_template</field>
    <field name="print_report_name">'Product Labels WIDTHxHEIGHT mm'</field>
</record>
```

> Label baru akan **otomatis muncul di wizard print** karena wizard memfilter semua
> `ir.actions.report` dengan `model = 'print.product.label.line'`.

---

### Langkah 3 — Buat Template QWeb

Tambahkan template di `report/product_label_templates.xml`:

```xml
<template id="report_product_label_WIDTHxHEIGHT_template">
    <t t-call="web.html_container">
        <t t-call="web.basic_layout">
            <t t-foreach="docs" t-as="label">
                <t t-set="qty" t-value="1"/>
                <t t-if="label.qty" t-set="qty" t-value="label.qty"/>
                <t t-foreach="list(range(qty))" t-as="index_qty">
                    <div class="page" style="page-break-after: always;">
                        <!-- Sesuaikan Hpx dan Wpx dengan ukuran label (mm × 96/25.4) -->
                        <div style="height: HEIGHTpx !important; width: WIDTHpx !important;">
                            <table class="table" t-att-style="'height: 100%; border: {};'.format(
                                '%dpx solid #777;' % label.wizard_id.border_width
                                if label.wizard_id.border_width else '0')">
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
```

**Variabel yang tersedia di template:**

| Variabel | Keterangan |
|---|---|
| `label.product_id.name` | Nama produk |
| `label.product_id.lst_price` | Harga jual |
| `label.product_id.default_code` | Kode internal (SKU) |
| `label.product_id.barcode` | Barcode produk |
| `label.product_id.currency_id` | Mata uang (symbol, position) |
| `label.wizard_id.humanreadable` | Tampilkan angka di bawah barcode |
| `label.wizard_id.border_width` | Lebar border label (px) |
| `label.qty` | Jumlah label yang dicetak |

---

### Langkah 4 — Upgrade Module

Setelah menyimpan file XML, upgrade module di Odoo:

```
Settings → Apps → Custom Product Labels → Upgrade
```

Label baru akan langsung muncul di wizard print tanpa konfigurasi tambahan.

---

## Changelog

### 17.0.1.5.1 *(local)*
- Tambah template label 60×40 mm dan 60×40 mm (No Price) dengan field `kode_modal`
- Fix halaman kosong setelah setiap label pada template 60×40 mm (overflow `margin_top`)

### 17.0.1.5.1
- Perbaikan tampilan settings
- Tambah pengaturan label default per pengguna

### 17.0.1.5.0
- Tambah template label 66×25 mm
- Tambah cetak label dari pricelist
- Perbaikan tampilan wizard

### 17.0.1.4.0
- Tambah cetak label dari pricelist
- Perbaikan form wizard

### 17.0.1.3.3
- Refactor tampilan konfigurasi settings

### 17.0.1.3.0
- Tambah model untuk tipe label
- Tambah field "Custom Value" pada label lines

### 17.0.1.0.0
- Migrasi dari versi 16.0

---

## Credits

**Authors:** [Garazd Creation](https://garazd.biz)

Our mission is to create convenient and effective business solutions based on the Odoo ERP system — eCommerce, marketing, SEO, marketplace integration, and product label printing.
