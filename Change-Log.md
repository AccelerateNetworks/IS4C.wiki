### 1.7.0-2015.08.05 
New features:
* Backend ScheduledEmails plugin
  for building templated email, queueing them,
  and sending them to owners.
* New SameDayReporting task to continually roll
  current day transaction data into dlog_15 for
  semi-real-time reporting on recent sales.
* (Dev) new CorePage class to work towards unifying
  how pages are built on the front and back end.
* Per-store per-item editing is supported in HQ mode
  with both the item editor and product list. In HQ
  mode the product table uniqueness constraint shifts
  from upc to (upc, store_id). If there's a uniqueness
  constraint in SQL you will have to update that
  yourself.
* Sale batches can be assigned to particular stores.
* Cashiers can be assigned to particular stores.
* New report listing all sale items for a given day
* New report listing PLU items and their SKU mapping
  status.
* Multi-store integrity checking tools to locate items
  that do not belong to any store or items that only
  exist at some subset of stores
* Advanced batch editor allows editing the batchList
  table more-or-less directly.
* New task for emailing periodic system status info

Improvements:
* Email receipts can be sent with HTML
  template
* Purchasing-related reports are included in
  the All Reports page
* Co+op Deals pricing data on X/$Y style sales
  is captured during import so signage matches.
* The 12 and 16 signage layouts were tweaked to fit
  on Co+op Deals pre-printed templates
* Bad scans has a current-day option
* Symlink handling when running Office on Windows is
  better. This is still not a recommended production
  configuration.
* Terminals no longer offer cashback on refund transactions.
* Co+op Deals import pads UNFI skus in the same manner
  as the UNFI catalog import.
* Assigning email receipts to an account adds a memlist
  notification for the cashier.
* EpScaleLib generally works better after more real world
  testing.
* Super department editor links to the department settings
  report for auditing / big-picture view. Departments that
  lack a parent super department are starred and color
  highlighted.
* Expanded batchType table has fields for signage options,
  special order options, and editor display.
* Updated sync script for CiviCRM 4.6.2
* (Dev) Member type editor has unit tests built in.
* Exclude checkboxes on signage tools. Idea is to simplify
  reprinting just a couple signs from a larger set.
* (Dev) Authentication related tables now have models and
  are created at install in the same manner as all other
  tables.
* Department editor requires users to login.
* New groupSalePrice column for batches to allow sales
  using a wider variety of price methods.

Bug fixes:
* CustomerNotifications and IgnoredBarcodes are checked
  correctly on the lane's update tab.
* Importing the entire Co+op Deals file no longer leaks
  inUse=0 items into batches
* Work-in-progress tables for re-doing customer accounts
  no longer appear as available updates
* Ad text import preserves existing values as intended.
* Fixed a configuration reference when recreating member
  related views.
* Creating shelftags by brand works correctly.
* Creating new vendors via Item Maintenance => Vendors was
  broken.
* Changing SRPs in the vendor batch tool updates batch
  entries too as needed.
* Lane no longer crashes if php_gettext is missing.
* The "narrow" tag layout creates valid EAN13s when needed.
* Member type editing no longer expects memdefaults to exist.
* Speadsheet imports no longer do any length-checking. Validation
  is the data processing method's responsibility

