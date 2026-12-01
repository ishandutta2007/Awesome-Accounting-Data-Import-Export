# Awesome-Accounting-Data-Import-Export

# Awesome Accounting Data Import & Export [![Awesome](https://awesome.re)](https://awesome.re)

Top Accounting Data Import Export (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source accounting data import & export tools, ELT/ETL financial data pipelines, bank statement & OFX/QIF/CSV converters, OCR invoice & receipt parsers, unified accounting APIs, and commercial SaaS platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [ELT/ETL Data Pipelines & Accounting Connectors](#eltetl-data-pipelines--accounting-connectors)
  - [Bank Statement, OFX, QIF & CSV/Excel Importers](#bank-statement-ofx-qif--csvexcel-importers)
  - [OCR Invoice, Receipt & PDF Financial Data Extractors](#ocr-invoice-receipt--pdf-financial-data-extractors)
  - [Workflow Automation & Webhook Sync Engines](#workflow-automation--webhook-sync-engines)
  - [Unified Accounting APIs & Open-Source Ledger Suites with Bulk Import/Export](#unified-accounting-apis--open-source-ledger-suites-with-bulk-importexport)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### ELT/ETL Data Pipelines & Accounting Connectors

* [Airbyte](https://airbyte.com) - Leading open-source data integration platform featuring pre-built connectors for QuickBooks, Xero, NetSuite, Stripe, Shopify, Chargebee, and SQL data warehouses. ([Source Code](https://github.com))
* [Meltano](https://meltano.com) - Open-source DataOps and ELT platform built on the Singer specification with community taps and targets for QuickBooks, Xero, FreshBooks, and Stripe. ([Source Code](https://github.com))
* [dlt (data load tool)](https://dlthub.com) - Open-source Python library for extracting, normalizing, and loading data from REST accounting APIs and payment gateways into structured databases. ([Source Code](https://github.com))
* [Apache Hop](https://apache.org) - Open-source data orchestration and data integration platform for visual CSV/Excel/XML/JSON accounting transformations and bulk database loads. ([Source Code](https://github.com))
* [Apache NiFi](https://apache.org) - Easy-to-use, powerful system to process and distribute financial data files across ERP, SFTP, and database endpoints with full data provenance. ([Source Code](https://github.com))
* [Pentaho Data Integration (Kettle)](https://github.com) - Mature open-source ETL tool widely used for complex chart-of-accounts mapping, journal entry transformations, and ERP migrations.
* [CloudQuery](https://cloudquery.io) - High-performance open-source ELT framework written in Go for syncing Stripe, Shopify, and SaaS financial records into PostgreSQL or BigQuery. ([Source Code](https://github.com))

### Bank Statement, OFX, QIF & CSV/Excel Importers

* [ofxparse](https://github.com) - Open-source Python parser for Open Financial Exchange (OFX/QFX) bank and credit card statement files.
* [ofxtools](https://github.com) - Pure Python library for working with OFX banking data, including bidirectional conversion and OFX client/server utilities.
* [csv2ofx](https://github.com) - Open-source Python CLI tool and library for converting CSV bank exports into standard OFX and QIF formats for accounting imports.
* [beancount-import](https://github.com) - Semi-automatic web UI and Python framework for importing, deduplicating, and categorizing bank CSV/OFX/Mint statements into double-entry ledgers.
* [smart_importer](https://github.com) - Machine-learning-powered plugin for Beancount and Fava that automatically predicts account postings during bank CSV/OFX imports.
* [ledger-autosync](https://github.com) - Open-source tool for automatically downloading OFX bank transactions and synchronizing them with Ledger/hledger without duplicates.
* [Firefly III Data Importer](https://firefly-iii.org) - Dedicated open-source web tool for bulk importing CSV files, CAMT.053 XML, and bank API feeds (GoCardless/Nordigen, Spectre) into accounting ledgers. ([Source Code](https://github.com))
* [actual-importer / actual-tap](https://github.com) - Open-source bank sync and QIF/OFX/CAMT.053/CSV import utilities built for Actual Budget.

### OCR Invoice, Receipt & PDF Financial Data Extractors

* [Invoice2Data](https://github.com) - Open-source Python library and CLI tool that extracts structured fields (vendor, invoice number, date, line items, totals) from PDF invoices to CSV/JSON/XML.
* [Paperless-ngx](https://paperless-ngx.com) - Open-source document management system that OCRs, tags, and exports structured metadata from scanned invoices, receipts, and bank statements. ([Source Code](https://github.com))
* [Tabula](https://tabula.technology) - Open-source tool for liberating tabular transaction data trapped inside PDF bank statements and financial reports into clean CSV/Excel spreadsheets. ([Source Code](https://github.com))
* [Camelot](https://readthedocs.io) - Open-source Python library that makes it easy to extract tables from PDF bank statements and export them to Pandas/CSV/Excel. ([Source Code](https://github.com))
* [Docling](https://github.com) - Open-source document parsing toolkit by IBM Research that converts complex PDF invoices and financial tables into structured JSON/Markdown.
* [Surya / Marker](https://github.com) - High-accuracy open-source OCR and layout analysis toolkit for extracting line-item tables from multi-language invoices and receipts.

### Workflow Automation & Webhook Sync Engines

* [n8n](https://n8n.io) - Fair-code / open-source workflow automation tool with native integrations for QuickBooks, Xero, Stripe, Shopify, Google Sheets, and accounting webhooks. ([Source Code](https://github.com))
* [Activepieces](https://activepieces.com) - Open-source no-code automation platform (Zapier alternative) for syncing invoices, payments, and customer records across finance tools. ([Source Code](https://github.com))
* [Windmill](https://windmill.dev) - Open-source developer workflow engine for writing scheduled Python/TypeScript scripts that sync e-commerce payouts and journal entries. ([Source Code](https://github.com))
* [Automatisch](https://automatisch.io) - Self-hosted open-source Zapier alternative for automating bidirectional data transfers between web apps and spreadsheets. ([Source Code](https://github.com))

### Unified Accounting APIs & Open-Source Ledger Suites with Bulk Import/Export

* [Panora](https://panora.dev) - Open-source unified API platform enabling standardized read/write sync across multiple accounting, CRM, and billing platforms. ([Source Code](https://github.com))
* [Odoo Accounting](https://odoo.com) - Open-source ERP and accounting suite featuring native CSV/Excel bulk import/export templates, OFX/CAMT.053/QIF bank feeds, and accounting migration tools. ([Source Code](https://github.com))
* [ERPNext Data Import Tool](https://erpnext.com) - Built-in bulk spreadsheet import/export engine supporting chart of accounts, opening balances, journal entries, invoices, and payment reconciliation. ([Source Code](https://github.com))
* [Akaunting](https://akaunting.com) - Free, open-source accounting platform with native Excel/CSV import and export modules for transactions, invoices, bills, and contacts. ([Source Code](https://github.com))
* [GnuCash](https://gnucash.org) - Double-entry accounting software supporting OFX, QIF, MT940, and customizable CSV import/export wizards. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [SaasAnt Transactions](https://saasant.com) - Bulk accounting data import, export, and delete tool for QuickBooks Online, QuickBooks Desktop, and Xero supporting Excel, CSV, and IIF files.
* [Transaction Pro (Rightworks)](https://transactionpro.com) - Dedicated utility for bulk importing, exporting, and deleting transactions and lists between Excel/CSV and QuickBooks or Xero.
* [Synder](https://synder.com) - Automated multi-channel accounting sync platform connecting Stripe, Shopify, Amazon, PayPal, and Square with QuickBooks, Xero, and Sage Intacct.
* [A2X](https://a2xaccounting.com) - E-commerce accounting automation tool that posts summarized settlement journal entries from Amazon, Shopify, eBay, and Walmart into Xero and QuickBooks.
* [Dext Prepare](https://dext.com) - Cloud pre-accounting platform that extracts line-item data from receipts, bills, and bank statements and exports directly to accounting ledgers.
* [Xero Data Export & Import (Native Tools)](https://xero.com) - Built-in CSV/TXT bulk import and export tools in Xero for invoices, bills, manual journals, bank statements, and chart of accounts.
* [Codat](https://codat.io) - Universal business data API enabling real-time bidirectional read/write sync with QuickBooks, Xero, Sage, NetSuite, and commerce platforms.
* [Fivetran](https://fivetran.com) - Fully managed cloud ELT data pipeline service with enterprise connectors for NetSuite, QuickBooks, Xero, Stripe, and SAP into cloud warehouses.
* [Zapier](https://zapier.com) - Cloud workflow automation platform connecting QuickBooks, Xero, FreshBooks, Wave, and Stripe with thousands of business apps without code.
