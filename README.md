# PrintBiz Studio

A lightweight browser-based business manager for a small 3D-printing shop.

## Features
- Product catalog and estimated print-cost / suggested-price calculator
- Editable material, electricity, machine, labor, packaging, channel-fee and margin assumptions
- Filament spool inventory with low-stock reminders
- Order tracking with sales channel, status and tax collected kept separate
- Print queue with queued / printing / done / failed statuses
- Expense log and basic startup break-even planning
- JSON export and import backups

## Publish with GitHub Pages
Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.

The expected site address is https://samanthalemay-creator.github.io/printbiz-studio/

## Data and backup
This first version stores data in local storage in the current browser profile. It does not automatically sync between devices. Export backups regularly; importing a backup replaces the data currently stored in that browser.

Pricing assumptions are illustrative and editable. Verify current marketplace fees, shipping costs, and tax obligations for your business. Sales tax collected is tracked separately and excluded from sales revenue totals.
