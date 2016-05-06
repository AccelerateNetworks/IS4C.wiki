* [Version 2.1](#210-20160506)
* [Version 2.0](#200-20160331)
* [Version 1.10](#1100-20160121)
* [Version 1.9](#190-20151217)
* [Version 1.8](#180-20150909)
* [Version 1.7](#170-20150805)
* [Version 1.6](#160-20150710)
* [Version 1.5](#150-20150610)
* [Version 1.4](#140-20150515)
* [Version 1.3](#130-20150402)
* [Version 1.2](#120-20150306)
* [Version 1.1](#110-20150209)
* [Version 1.0](#100-20141204)
* [Version 0.9.17](#0917-20140911)
* [Version 0.9.16](#0916-20140801)
* [Version 0.9.15](#0915-20140603)
* [Version 0.9.14](#0914-20140516)
* [Version 0.9.13](#0913-2014-04-30)
* [Version 0.9.12](#0912-20140402)
* [Version 0.9.11](#0911-2014-03-19)
* [Version 0.9.10](#0910-2014-02-20)
* [Version 0.9.9](#099-2014-01-31)
* [Version 0.9.8](#098-2014-01-24)
* [Version 0.9.7](#097-20140117)
* [Version 0.9.6](#096-20140108)
* [Version 0.9.5](#095-20131213)
* [Version 0.9.4](#094-20131206)
* [Version 0.9.3](#093-20131127)
* [Version 0.9.2](#092-20131115)

## 2.1.0-2016.05.06
Additions:
* New 2-up sign layout with giant price font
* Overhauled scanner-scale driver (see #682)
* Tags w/o prices layout for signing variably
  priced items.
* Whether batches can apply to single vs all
  stores can be restricted based on batch type.
* Non-admin users can access the site map if
  they have the "sitemap" permission.
* Lane mode that purposely does not check for
  schema incompatibilities (see #655)
* Receive All function to quickly mark an entire
  purchase order received-as-ordered.
* Inventory cache rebuilds can be triggered by a
  user on a limited basis that only examines the
  requested items rather than all items.
* New task to locate pricing discrepancies between
  stores
* Lane uses the same BaseLogger interface as
  Office. Log format and naming will be more consistent
  going forward.
* Card-type selection screen supported on iSC250
* Departments column dept_wicable to store default
  WIC eligibility

Improvements:
* ShelfAudit consistently uses storeID zero
  in non-HQ mode
* Cent symbol used on signs when price is
  under $1
* Open PLU finder can locate single available
  service scale PLUs
* Lane DA command allows 0%
* Trends report supports multi-store.
* Product updates log per-store changes
* Movement by price report shows $0.01 items
  by real price point
* Saving members makes a single call to the REST API
  which should avoid many (but not all) situations
  where order of modules matters. (see #681)
* Customer counts report supports multi-store.
* Single product movement supports multi-store
* Deleting vendor SKU mappings no longer requires
  an entire page reload
* Edit items from advanced search saves more
  efficiently
* Linea scanner supported on batch & shrink entry
* Gift cards are configurable when using Paycards
  plugin
* Inventory tools account for current day's
  shrink activity

Fixes:
* Total row aligned properly on department
  movement report
* Corrected links in batch editor
* Corrected model name in batch tag creation
* Voiding items following price override
  (see #677)
* Delete batches with weird characters in the name
* SameDayReporting pulls records from multiple
  stores correctly.
* Run-time parse errors are logged
* PriceCheck lane plugin works again
* Datepicker on receipt lookup displays correctly
* Fixed an error occuring when member search
  returned exactly one result
* Use correct XML path to get card balance from
  auth responses
* Avoid overly large strings when transfer()ing
  data (see #704)
* DB driver detection chooses a default that
  actually exists
* Saving vendor delivery schedule (see #712)
* Fix special character errors in product list
  (see #720)
* Fix error in PLU SKU report IN clauses
* ActiveX transactions are voidable (if the
  card type supports it)

Dev:
* Added debug script to locate broken modules
  (see #683)
* Sample configure script to provide guidance
  for building PHP from scratch.

## 2.0.0-2016.03.31
The big feature here is official support for managing
multiple stores. The inner workings of "HQ Mode" are
discussed in some depth here:
https://github.com/CORE-POS/IS4C/issues/673

The intention remains for Store entities and IDs to be
optional in a single store (or non-HQ) setup. Any bugs
resulting from lack of store info in single store should
be reported.

Installing dependencies from Composer is effectively
required in HQ mode but still optional in single store mode.

Upstream is no longer using single store mode so it's not
getting the same degree of production testing that it would
have in the past. If there's sufficient volunteers, future
cycles may include a beta or release candidate version that
early adopters can try out in a real single store environment
and give feedback before the official release. There's very
little different about the lane but the backend may have some
oddities left to find. If you upgrade, run into trouble, and
don't want to file bug reports and wait for fixes, the best
first step would be to create a record in the Stores table
 with storeID=1.

NEW FEATURES:
* Pluggable module for customizing receipt "Thank you" line(s)
* JSON-RPC webservices to remotely trigger item and member
  synchronization to lanes
* New report listing all vendors
* New report listing all tenders from a cashier or lane on
  a given date
* New API for system monitoring (see #656)
* New report listing suspended transactions that were not resumed
  for a given date.
* Lane debug tab shows extensive information about current
  character set settings for web server and database connection
* SatelliteStore plugin to transfer transaction data from satellite
  stores to HQ via Redis (tested) or pure SQL (not tested)

IMPROVEMENTS:
* Store selector on many (but not nearly all) reports
* Generally expanded unit testing
* Apostrophes allowed in brand and description (#626)
* Default item editor view driven by store network
* Default store selection for reports driven by store network
* Advanced search includes price rule types
* Disabled tenders supressed from tenderlist.php (#632)
* SalesBatchTask activates per-store batches
* Restructuring so that plugins can effectively toggle
  receipt printing to off at the beginning of a transaction
* Overhaul of lane javascript using jQuery deferreds with
  AJAX and separating javascript out of .php files.
* Bottle return related settings overlap sensibly where
  possible
* User authentication uses stronger password hashing
  (requires shim from composer w/ PHP < 5.5)
* ShelfAudit supports store IDs
* Perpetural inventory tools support store IDs
* Frequently run tasks no longer clutter logs with start/stop
  entries
* LDAP auth works with servers that do not permit anonymous
  search
* Over/short plugin supports store IDs
* SPINS submission supports separate stores
* UNFI invoice download supports separate stores
* Price override shows unit price instead of total (#672)

BUG FIXES:
* Corrected a save issue in origins editor
* PO command works again (#629)
* Handle streams correctly for error messaging when syncing tables
  via mysqldump (#625)
* Fixed problem saving printer port setting (#641)
* Problems with SimpleBackup (#646)
* Column type is more consistent across PDO and MySQLi
  wrappers
* Product list issues #653 and #654
* Item editor subdepartment defaults to none (#662)
* CCReport form did not work
* Floating point equality issue in NoChangeTender (#669)
* Extra /s no longer grow over time on lane URLs
* DA command overrides previous discounts (#667)

DEPRECATIONS:
* The efsnet tables are no longer populated when running
  integrated transactions or shipped to the server. This
  reduces end-of-transaction lag.
* The TenderTapeGeneric view is no longer used.

## 1.10.0-2016.01.21
This is almost entirely an Office release.
Lane-side changes are very minimal.

Removed Features:
The legacy receipt views for grouping items by superdepartment
are no longer created on install. Existing views will still be
supported. The configuration option only appears if the
views still exist.

New Features:
* Change logging for edits to members similar
  to what occurs for products.
* Simple list builder in ShelfAudit plugin
  with handheld (iUNFI) support
* Item editor supports uploading item and
  nutrition fact images
* Tools to capture nutrition info and generate
  corresponding images
* Out-of-sync fields are flagged when editing
  multistore items
* Transaction archiving crashes on purpose if
  rotating data fails. This prevents any data that
  has not been rotated from being deleted.
* Advanced search, group item edit, and department
  editor all support discount and line-item-discount
  combination with the same options as the item
  editor.
* Open rings are now subject to the department's
  line item discount setting.
* Movement report by like code

Improvements:
* Member search returns results more quickly,
  displays tabular, sortable results, and
  can search by phone number.
* Office user management UI refined to show
  more information and link between tools
  more easily
* Neither lane or office defaults to mysql
  if mysqli or PDO is available
* Report Metrics task includes OS, PHP, and CORE
  version information
* Manual sale sign tool has date fields
* Purchase orders include a store identifier
* Vendor breakdowns list (and save) the multiplier
  they're using
* Transaction archiving will create missing dlog
  views in monthly mode
* Cashier bar graph report shows notification if
  necessary image directory is missing
* Vendors can be marked inactive as well as
  "deleted". The latter is more like merging with
  another vendor's catalog.
* New vendor fields to store address information
* Office install pages include Help overlay that links
  to much more complete wiki entry
* Shrink report skips unnecessary trans_subtype filter

Fixes:
* EMV Void was using wrong request type
* ADOdb contructors updated for PHP7 compatibility
* DDD ajax callback sets header correctly
* New member type specifies form action
* CLI instructions for updating lane database tables
  are correct
* Inventory tracking calculates received quantities
  correctly
* Shelf audit report supports multistore
* custPreferences table no longer nags about misspelled
  ID column
* Database connectivity check is no longer case sensitive
* DTrans::$DEFAULTS wrapper deals with store_id correctly
* Product change logging uses real timestamp rather than
  trusting the product record
* Price and cost are capped at $999.99 to prevent column
  overflow errors.
* Office namespace resolution handles Windows paths
* Saving blank lane settings into an array value results
  in an empty array rather than array(0).
* UPC parsing sets trans_subtype as expected.

Dev:
* Test coverage increased
* Closing PHP tags largely eliminated
* under_score method usage with SQLManager reduced
* FAKE build script for f-sharp fiddling

## 1.9.0-2015.12.17
New features:
* Live inventory tracking & generating purchase orders
  https://github.com/CORE-POS/IS4C/wiki/Tracking-Inventory
  This works OK on a smaller scale basis. It's probably not
  ready for "start running perpetual inventory on everything
  tomorrow". Questions and comments are welcome on the github
  issue if anyone else is experimenting with this.
* New web UI to configure NewMagellan (ini.json is used instead
  of ports.conf if the newer file is present & has config info)
* New report lists all transactions reveresed using the UNDO
  command
* Sign pricing style editor allows for 2/$3, $1 off, 25% off
  style signs
* CustomerNotification callbacks that run after a specific member
  number is entered at the register
* After-ring item multiplier command. Type *2 to ring the current item
  two more times.
* Item editor always shows one tab per store in HQ mode
* Permissions for all back end pages are editable and can be
  changed from the defaults
* WIC mode for ringing in eligible items and verifying vouchers. This
  is likely MN-specific
* Tool to audit items in a department for tax/fs discrepancies

Improvements:
* Advanced search filters by vendor better
* Multiple months' Co+op Deals item lists can co-exist
  in the system at the same time.
* Scheduled emails are deleted from the queue if no address
  is available on the send date.
* Super and regular department editors now save on an enter
  keypress
* Reports export as XLSX is the appropriate lib is installed
  (composer). XLS is still used as a fallback.
* Receipt header/footer/etc text editor is discoverable and
  themed properly
* PDCX support for CA EMV. Strictly based on spec; I have no
  way to test/verify
* PDCX signature capture support
* Special order system is closer to being store-indepedent
  although likely still has a WFC quirk or two
* Suspended members can be excluded from the members report
* The text before a report body now lists the number of
  rows.
* Better handling of blank/null dates
* 2-up and 4-up signage layouts match Co+op Deals font size/placement
* Shrink receipt can be disabled
* Built-in reports supported load-balancing reads
* Advanced search allows entering multiple UPCs
* OverShort tool can run per-register as well as per-cashier
* Vendor batch tool flags items that can come down in price as well
  as those that need to be increased
* Back link on receipt lookup restores form state
* Batches can be imported & exported as JSON
* Tools for editing purchase orders are more robust
* Lane plugins can specify a database in models like Office plugins
* Card terminal resets on login
* Item editor module that polls lanes for the item's status runs
  in the background rather than delaying page load

Bugfixes:
* Add cashier tool no longer skips over available IDs
* Autocomplete works correctly on all member fields
* Item search does not reference store_id in single store mode
* Themed special order entry page (many)
* Non-stacking discount setting works correctly
* Added store_id filtering in HQ mode in several places
* Receipt lookup by both department and tender works correctly
* Re-queueing tags no longer duplicates them
* Identical equity payments occuring on the same second are
  tracked correctly
* Column type REAL handled correctly when using MySQLi and
  analyzing database structures

Under the hood (dev):
* Expanded front and back end unit testing. Integration with
  Code Climate to analyze coverage.
* General code clean-up especially with de-duplication and
  breaking up very long methods into discrete pieces
* BasicModels no longer require generated accessor methods
* Front and back end plugins both inherit from a common CorePlugin
* DBMS-specific code broken out of SQLManager into a set of adapaters
  classes.
* All PHP7 issues that the automated compatibility checker can find
  have been addressed.

## 1.8.0-2015.09.09
New features:
* Certified support for EMVX using VX805.
* Ringing in items w/ products.inUse=0 no longer
  results in a cashier-facing error. Occurences are
  logged. Backend task can monitor occurences and
  send email notifications.
* Signs can be printed from shelf tag queues. This
  effectively makes signage queable one item at
  a time.
* Purchase orders include a per-item chart of accounts
  value that is auto-assigned on creation but manually
  editable as needed.
* New purchase order export format corresponding to
  UNFI website's upload order format.
* Open purchase orders can be properly resolved by
  entering the received quantities and costs.
* Chart of account numbers can be attached to tenders,
  tax rates, and member discounts. With previous functionality
  attaching account numbers to POS departments this will
  help provide reporting that's more directly compatible
  with different accounting systems.
* New tool set for importing NCG EDLP pricing limits and
  attaching related pricing rules to affected items.
* WIC Plugin to import a list of eligble items and report
  against both currently stocked items and items available
  from existing vendor catalogs.
* (Developer) new member data schema can be safely
  created. A one-time task can migrate data and write
  operations update both the old and new tables. Using
  the new schema as authoritative is still not suggested.
* (Developer) common CorePage parent class that both front
  and back end pages inherit from.
* (Developer/Administrator) ability to designate multiple
  backend read-only databases. The primary database still
  needs to be used for any writes, but read-only operations
  can be load-balanced across multiple servers. Presumably
  read-only servers are replicating the primary database.
  FannieReportPage instances are handed a read-only connection
  by default. Configuring read-only servers with SQL users
  that only have read permission is recommended.
* New house coupon minimum types C, C+ for required department
  purchase in quantity rather than $ amount.
* (Developer) new EquityPaymentPlans structure for defining
  schedules of required payments and due dates.
* Batch history is available as an overlaid report on the
  item editor.

Adjustments:
* Configurable default signage layout on products tab.
* Entering customer email auto-trims whitespace
* QuickKey error dialog is touch/click enabled
* Sale signs are sorted alphabetically by brand then
  description
* products.auto_par is calculated as average daily quantity
  sold excluding days with sale pricing.
* Merging new/missing queries into Co+op deals batches
  ignores inUse=0 items.
* (Developer) MemberREST::search has an optional argument to limit
  results to just names and numbers rather than fully populated
  member objects with all fields. Its much faster.
* productUser.signCount column designates when an item needs
  multiple sale signs (stocked multiple locations, dual bulk bins,
  etc)
* Vendor-pricing batch lists "raw" SRP as well as price with
  rounding rules applied.
* New, class-based replacement for the old delete item page.
* (Developer) Newer version of tablesorter is available as an option
  in FannieReportPage. Report tables support the full backend menu
  and are appropriately bootstrap styled when this is enabled.
* Vendor departments are re-titled in the UI as "subcategories"
  to reduce differing usage of the term "department".
* Browse vendor catalog lists price and department consistently
  regardless of whether item exists in products. Subcategory is
  auto-selected when only a single option exists.
* Help text overlays in the vendors section have been expanded
  with greater detail.
* Advanced search result limit increased from 2500 to 5000
* products.advertised column renmaed as products.batchID
* Full item change history available to view from price
  and cost histories.
* Backend home page is configurable and does not need to be the
  item editor.
* Lane class autoloader is streamlined to ignore irrelevant
  directories and thus run faster.
* taxrates table is syncable from Office to Lanes.
* Backend submit and reset button pairs have consistent spacing, styling,
  and CSS classes.
* New lane XML parser than supports XPath queries. Performance
  difference is pretty marginal.
* Super department(s) excluded from sales when calculating patronage
  is cutomizable rather than assuming zero.

Fixes:
* products.discount saves correctly in HQ mode
* Single shelftags can be deleted from queues
* Member purchases for the current day are no longer reported
  twice when dlog_15 includes current-day transactions.
* Deleting batches will only take items off sale if the
  batch dates are current.
* Shelftags are queued correctly when adding items via browse
  vendor catalog.
* Corrected a bad page link in vendor breakdowns
* Lane does not generate a capturedSignatureID value. Avoids
  key conflicts when shipping data to the server.
* Store records are properly optional when operating in single
  store mode.
* Creating new cashiers works in HQ mode
* Report META_BOLD does not break sorting.
* Item editor trims leading zeroes on UPCs longer than 13 digits.
* Vendor notes field saves correctly.
* Likecode lines in batches expand correctly in HQ mode
* Custom, vendor-specific upload tools respect items' default
  vendor setting when updating costs.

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

### 1.6.0-2015.07.10
New Features:
* Pricing Rules can be attached to products. These
  are a replacement for the boolean variable_pricing
  flag in prodExtra and can store additional
  information.
* Many report forms can toggle between a department
  range and a department multi-select
* View/export table shows the raw content of any table
* Certified support for PDCX using VX805
* Working support for EMVX using VX805
* New MemberREST API for reading and writing customer
  accounts. Prep work for refactoring the underlying
  data structures.
* Support for ePlum (consider as Beta)
* New FloorSections deprecates parts of prodPhysicalLocation.
  Allows for more generic locations, e.g. "Aisle 1", without
  requiring more details of exact position on a shelf
  (although that detail is still supported)
* New Notifications mechanism for displaying per-account
  messages during customer transactions.
* Support for RabbitMQ as a communication channel
  between POS and the hardware driver (consider as Beta)

Improvements:
* Co+op Deals signs print better in 12 and 16 layouts.
  Also includes both light and dark variants.
* Single tags can be deleted from shelf tag queues
* Auto-linking to receipts in reports works with
  datetimes as well as dates
* Item editor has cost history as well as price history
* SQLManager reports connection errors correctly
* Allow canceled transactions in receipt lookup
* Batch permissions apply to all batch-related tools
* Item editor prepopulates when vendor SKUs are entered
  as well as UPCs
* Service scale online/offline indicated in item editor
* Default SRP PriceRounder rounds differently based
  on different price ranges
* New item entry selects the most common department
  if the correct value cannot be guessed
* Map vendor SKUs when pulling long desriptions from
  NCG signage data
* Bootstrap'd version of special order tools
* Editor allows for per-name discounts on memberships
* BlueLine is configurable using shortcodes/placeholders
* Item sign description allows newlines for greater
  control in sign layout
* Receipt lookup links to raw database records
* Breakdowns and SKU maps link directly to products
  for quick checking/comparisions
* Co+op Deals import captures all items, including not-carried.
  New merge feature adds Co+op Deals items to existing batches.
  Use case: new item was brought in after the batches were
  created.

Bug Fixes:
* Vendor pricing batches only show items that
  are assigned to that vendor
* Vendor catalog import trims zeroes on > 13 digit UPCs
* UNFI invoice auto-imports don't create duplicate entries
* Department names with ampersands work correclty when
  editing via product list.
* Membership tab of Office install/config no longer trashes
  views
* Refund key cannot be used in conjunction with voids
  or tenders.
* Vendor discount rate adjusts costs correctly.
* Fixed a fatal error in AuditLib that prevented email notifications
* Cashier and transaction number restored correclty after UNDO

### 1.5.0-2015.06.10 
* NOTABLE
  * New API methods used to draw department selection
    forms on reports with consistent behavior. Support
    for departments as a multi-select rather than range
    is mostly in place but not active yet.
  * Member-only option for cashback on CC terminal
  * Default vendor upload tool show progress similar to
    the dedicated UNFI tool. The release also fixes a
    between-versions bug where the progress-meter uploads
    did not honor the check digit removal selection.
  * Common backend javascript moved into core.js, in particular
    for chaining super-regular-sub departments
  * Proof-of-concept Bitcoin plugins using Stripe, bitcoinpay.com.
    Both show a QR code on the lane to collect payment.
  * BasicModel classes' command line options now include generating
    documentation in github-flavored markdown.
  * Reserved item flags starting at bit 17 for project use. Sample data
    includes default bits for organic and gluten-free. UNFI catalog import
    sets these bits appropriately.
  * Limits on tender entry and department open rings can be configured
    as hard limits instead of bypassable warnings.
  * Newer, bootstrap compatible version of tablesorter added (v2.22).
    Automatically enabled when menus are requested on HTML report ouput.
  * New PriceRules, PriceRuleTypes replaces prodExtra.variable_pricing
    for indicating items that do not follow hierarchical margin targets.
    Some, but not all, related settings are exposed in the margin
    section of the item editor.
  * FannieCRUDPage is pretty awesome for rapidly deploying simple
    table editors.
  * New last sold column in products and related task track the last
    date a given item was sold.
* MINOR
  * Members report is linked correctly to the generic,
    modern one as opposed to the WFC one
  * Added execution/draw times to backend pages
  * New report lists the usage stats automatically collected
    about which backend pages/tools are visited most often
  * New settings to disable lane receipt on suspended and/or
    canceled transactions
  * Lanes automatically work around symlinking issues on Windows
    so jQuery works out of the box.
  * UNFI and Select invoice auto imports use /tmp correctly to
    avoid permissions issues.
  * Spec InstaCart plugin
  * Out of stock rows in purchase orders are highlighted in red
  * Brand and vendor assigned correctly when creating products by
    browsing vendor catalog
  * New warehouse report on house coupon usage with silly levels of
    shopper detail.
  * New report on purchase order out-of-stocks
  * products.wicable visible in editor
  * Sale sign generation handles multiples (e.g., 3/$1) automatically
    in many cases
  * IgnoredBarcodes maintains a list of UPCs that should not scan, by
    design, at the lane. Applies primarily to produce stickers on items
    intended to be entered by PLU.
  * Scheduled tasks always create start and stop entries in the log.
  * Improved receipt grouping with automatic bottle deposits and refund
    comments.
  * New house coupon type %B applies coupon or custdata discount, whichever
    is greater.
  * New tool to feed Co+op Deals signage spreadsheet directly into PDF
    sign generator. Allows for precise prices when multiple price points
    could be used as well as identical in choices in sign sizes.
  * Backend pages are themed (i.e., Bootstrap) by default.
  * New backend plugin for building/managing QuickMenus and QuickKeys in
    database rather than numbered php files.
  * New advanced search options around pricing and cost
  * New spreadsheet import option for loading vendor department data.
* BUG FIXES
  * Co+op Deals import ignores non-inUse items
  * Vendor pricing batch ignores non-inUse items
  * Variable pricing checkboxes work on vendor pricing batch tool
  * Keep STDERR out of the dump file when syncing tables to lanes
    using mysqldump
  * Added missing SQLManager::getViewDefinition back in. Lost during
    refactor to a common SQLManager class.
  * Sample data loads more consistently from CSV
  * Shorter network timeout when remote syslog loggin enabled
  * Item status check page supports Linea scanner, tracks tag entry
    in queues better.

### 1.4.0-2015.05.15
Version 1.4 is a backend heavy release with
relatively few changes to the lane. The most
significant changes are migrating to github's
wiki as the primary documentation store and
overhauling the Sign and Pay driver for better
Linux support and no compile-time configuration.
Other changes are mostly incremental adjustments
to existing features and bug fixes.

* Whitespace corrected across all PHP files. Tabs
  are consistently four spaces. Line endings are
  consistently \n.
* Copied most built-in documentation to github
  wiki. Built-in docs now include links to the
  wiki noting it is the more updated source.
* A significant majority of pages now have content
  when the "Help" menu entry is used. This information
  could probably still be improved in many cases.
* New backend Search finds pages that match a search
  term. Pages searched are the same as the ones listed
  on the Site Map.
* Fixed potential recursive loop with namespaced
  class discovery
* Fixed table/view name case sensititivy issue.
  Applies primarily to MySQL on Windows.
* Better styled member editor modules contributed
  by @flathat
* Improved performance of BasicModel hook discovery
* Force batch only available on current date/time
  period batches to avoid potential mistakes.
* Dedicated item editor module for WFC online listings
  to reduce co-op specific fields in the generic
  item modules.
* Added SRP directly to vendorItems. Also added
  a modified column for change datetime tracking.
* Fixed issues related to switching the default
  database on an existing connection as well as
  creating databases on demand. The latter mimics
  previous CORE behavior.
* Fixed web-based config UI for LDAP authentication
* Custom catalog importers tailored to Alaffia and
  Garden of Life order guide formatting.
* New movement report by member type.
* Price rounding rules pushed into API class for
  better consistency.
* Margin calculations pushed into API class for
  better consistency.
* ItemModule adjusted to allow better testing. Not
  all modules have tests yet.
* Help modals are draggable and can be detached
  into a separate window if desired.
* Price change batch option "Trim Unchanged" removes
  items from a batch where the batch price matches
  the current retail price.
* Non-Movement can flag items as not inUse instead of
  just deleting them.
* Bugfix on "free" on-sale items
* Revised purchase order terminology contributed by
  @flathat
* New ProdCostHistory tracks cost changes similar to
  existing dedicated options for price and department
  changes
* Transaction data rotation checks for partition existence
  rather than assuming each partition was created correctly
  on the 1st day of the month.
* SignAndPay driver had a significant overhaul. It now
  builds three separate modules so that behavior is controlled
  by which module is configured rather than setting variables
  and flags at compile time. New driver => POS commands
  help ensure POS configuration matches the selected driver
  module.
* Support for remote logging in Office. Uses syslog protocol.
* Revised equity history report includes member's transactions
  from the current day.
* Brand column added to a number of reports
* Allow zero as a font size when generating barcodes. Using
  this will suppress text output of the barcode number.
* Width hints in bootstrap for improved rendering in Chrome.
* Database update UI supports tables in plugin-provided databases
* New vendor discount rate. Combines with shipping markup rate to
  adjust the vendor's catalog cost to an effective, real-world cost.
  Not all vendors will require this kind of adjustment.
* Fixed several bugs related to tax forgiveness on return transactions.
  EBT should work better now, although specifying a negative amount
  or omitting an amount so POS can autofill one is necessary.
  Tendering zero EBT and getting both change and tax right just doesn't
  work. It's a circular problem where each number depends on the other
  one.
* Batch editor notes items that are in multiple concurrent batches with
  a warning icon that shows the batch name on hover as well as links
  to the conflicting batch.
* Shelf tag queues can be renamed rather than always being super department
  names. The default still uses super department names but now they're editable.
* New report of all transactions where tax forgiveness occurred.
* Chaining selects for department hierarchy handles non-sequential
  departments better.
* Default view on batches is configurable.
* SQLManager::transfer sends multiple records in a single query for
  faster performance compared to one record per query.
* Vendor, member, and house coupons require authentication.
* Prev/next links on the member editor carry through to the
  result page after saving.
* Receipt lookup results are presented in a table with more detailed
  information about each transaction.
* Batch shelf tags are editable as well as queued shelf tags.
* New TagDataSource API class for greater consistency in generating
  shelf tag data from a number of tables. TagDataSource can be
  replaced with a plugin-provided alternative for stores with
  custom or complex rules about how tag data should appear.
* Added missing curtime() method back to SQLManager
* SpecialDept modules apply to item rings in the relevant
  department
* Modular receipt builds YOU SAVED lines correctly when
  merging same-item lines into a single receipt line.
* Fixed a bug when assigning the vendor SKU on a new item
* Added SKU mapping to default vendor import tool
* Fixed a weird bug with PHP equality and scan source
  prefixes.

### 1.3.0-2015-04-02
This release includes a new top level directory
named "common". This contains code that is
used by both Fannie and POS. Release notes will
now contain three subsections instead of just two.

Built-in documentation now includes a large link
to the github wiki. The information on these
built-in pages should be considered potentially
out of date.
https://github.com/CORE-POS/IS4C/wiki

Common Changes
* Exists!
* SQLManager class designed to support both
  POS and Fannie. Based largely on Fannie's
  version and uses adodb adbstraction library.
* tableDefinition() no longer calls tableExists().
  It's a redundant query that just wastes time.
* transfer() method uses prepared statements.
* Single copy of adodb5.

POS Changes
* NewMagellan options supports HidSharp library
  for managing USB connections. Requires mono 2.0+
  and libudev in Linux. Requires .NET 4.0+ tools
  in Windows although USB reliability in
  Windows is less of an issue at present.
* USB and Parallel using Win32 DLLs now use
  SafeFileHandles to eliminate compiler warnings.
* Added .csproj project file to NewMagellan to
  support using more conventional C# tooling to
  build: msbuild on Windows, xbuild with Mono.
* BasicModel supports convering an existing table
  to a view.
* PluginTest unit test optionally supports using
  PHP_CodeSniffer [via Composer] to parse plugin
  files in depth and report potential unsafe
  side effects. Also generates a lot of warnings
  (not errors) about PSR coding style.
* ini.json is maintained in parallel to ini.php
  but at this point ini.php is still the one
  used at run time.
* ReceiptLib::chargeBalance using configured values
  for AR department instead of hardcoding #s.
* Fixed a type-check but with member_subtotal setting
* BasicModel can add column to the beginning of a table
  correctly using FIRST.
* Tenders table includes new column TenderModule. Names
  the TenderModule used with that tender rather than
  maintaining a separate configuration setting.
* Revised selectSubmit.js to address double form
  submission issues.
* Uses SQLManager provided by "common". From a practical
  standpoint: don't call escape(); use prepared statements
  instead. If you insist on calling escape(), it now
  returns a string that *includes* single quotes around the
  value.
* Reprint receipt list omits manufacturer coupon amounts
  from total so on-screen totals should match physical
  receipts.
* Page qtty2.php replaced by QuantityEntryPage.php
* Weight in thousandths supported by setting both
  products.qttyEnforced and products.scale. Requires
  external, non-integrated scale to collect actual
  weight.
* New receipt sorting module to place coupon and
  member special lines near applicable items.
* New DefaultReceiptSavings API class for more
  flexible display & formatting of savings line(s)
* Line item discount security setting applies to open
  rings.
* Loud logins setting does double beep on page load,
  double beep on good password, triple beep on
  bad password.
* Lock screen supports barcode scan passwords now.
* Localization support via gettext enabled. New
  en_CA language file to change check to cheque.
* New your_logo_here.gif placeholder background
  (credit: flathat). is4c.gif is no longer tracked
  in git to avoid overwrites and merge messes.
  POS displays is4c.gif automatically if it exists.
* Configuration page shows contextual info/warning
  when lane number is set to 99.
* New Coop Cred plugin (credit: flathat)
  Plugin for maintaining Coop Cred, a system for endowing and managing
  debit accounts for members for purchases at the Co-op.
  There is a plugin for each of back-end and lane.
  See pos/is4c-nf/plugins/CoopCred/CoopCredSetup.php for details.
* New unit test for Paycards runs test transactions
  against actual processor gateways
* Cache matching column names in the session rather
  than re-checking after each transaction. Cache is
  invalidated if a transfer() query fails.

Fannie Changes
* Member correction pages for transfering
  or converting equity, AR, and patronage all
  include comment fields.
* Fixed redirect bug so login page is accessible
  for unauthenticated users.
* Improved version update instructions provided
  by the updates interface. Git commands listed
  are tested and more accurate.
* The name "Fannie" is configurable and can be
  replaced throughout most of the UI.
* New, bootstrap menu is converted to the older
  left-sidebar menu automatically for pages
  using the older look and feel.
* New data source class allows CoreWarehouse to
  hook into existing reports as an alternative
  to directly querying transaction records.
  Allows for different style and sometimes faster
  performing queries.
* Fixed graphing javascript to account for white
  space in human-readable report <table>s.
* Batch Report no longer relies on batchMergeTable
  pre-allocating data.
* Forcing a batch always update products.modified
  as well as other fields.
* Task to add incremental ID values to archived
  transaction records fixed (credit: flathat)
* Fixed bugs in equity history import #478
* FannieDB::get() creates non-existant databases
  if possible. This is consistent with behavior
  in earlier versions.
* New Coop Cred plugin (credit: flathat)
* New GeneralRangeReport supplies similar info
  to GeneralDayReport but across multiple dates.
* Both General Range & Day reports now have options
  to list sales by super department, department, or
  sales code depending on preference.
* d3.js line graph supports more than one line
* Cached reports can be refreshed manually by adding
  no-cache=1 to query string

### 1.2.0-2015.03.06
This release includes some changes in POS
appearance and optional interactions as
well as a few underlying data adjustments.

One specific area that merits attention
is house coupons using discount type "PD"
i.e. percent discount entered at any time
during the transaction. This should interact
more smoothly with member discounts from
custdata but since the underlying behavior has
changed stores using this type of coupon
should test before deployment to ensure discount
stacking works as expected.

POS CHANGES
* The DiscountModule API has changed pretty thoroughly.
  Multiple percentage discounts are now tracked separately
  during the transaction. Depending on stacking rules these
  are either added together or only the largest percentage
  is used. The total discount is still recorded as a single
  transaction record, but log records with upc DISCLINEITEM
  list the per-discount totals. Details:
  https://github.com/CORE-POS/IS4C/issues/410
* A large number of optional touchscreen buttons have been
  added to POS. Each is equivalent to an existing keyboard
  command. These buttons generally replace existing
  instructional text OR were added in dialogs where the
  cashier's options were implied rather than shown on screen.
  By convention buttons include the name of keyboard key in
  square brackets. Buttons for scrolling up and down only
  appear if the touchscreen setting is enabled, but buttons
  presenting instructional text always appear. If you dislike
  the appearance, the "always-on" buttons all use the CSS
  class "pos-button" and can be restyled with a store-specific
  CSS file. Details:
  https://github.com/CORE-POS/IS4C/issues/439
* POS now uses the dtransactions.tran_subtype fields on item
  records indicating the source of the item scan. Items entered
  via the scanner scale have subtype "SS" and items of unknown
  origin have subtype "NA". These two subtypes will begin appearing
  in transaction records immediately after upgrade. Optionally,
  keyboard macros and USB scanners can be reprogrammed to indicate
  a source. If desired, keyboard macros should apprend prefix "0XB"
  with will result in subtype "KB". USB scanners should append
  prefix "OXC" and will result in subtype "HI" (for HID). Details:
  https://github.com/CORE-POS/IS4C/issues/446
* POS ignores scanned barcode values immediately after a manual
  tare weight is entered. Actual scanned by-weight items can
  probably set a tare directly in the products table. Post an
  issue if this needs more granularity. Details:
  https://github.com/CORE-POS/IS4C/issues/441
* Transaction records with upc "DISCOUNT" are now recorded with
  trans_type "S". This is essentially a bugfix. They were always
  supposed to be recorded that way, but nevertheless this is
  now a change in behavior. In most situations the dlog views
  were implementing this transformation already.
* PrehLib methods memberID() and setMember() have been significantly
  refactored. Actual behavior should be unchanged. Developer
  details:
  https://github.com/CORE-POS/IS4C/commit/97f1dc01e70b9f15b726cd7926a161f952e6bb61
* New option to require manager approval on inactive memberships
* Max cash back for Paycards in a configuration setting. The IDTech
  code has more generic cashback buttons without implied values.
* Void limit now accounts for the item currently being voided.
* Line item discount command works with open rings.
* Transaction records with trans_type "L" now use trans_status "D"
  instead of trans_status "X". Log records should thus remain
  excluded in dlog views but not cause confusion regarding
  canceled / suspended transactions
* NewMagellan driver should now be able to find ports.conf and ss-output
  regardless of which directory it's executed from. Requires
  recompilation of course.
* Javascript selectSubmit function has an optional third parameter
  that allows for "filter-as-you-type" on the list. This is currently
  enabled on the member and product searches as well as department
  and tender lists.
* New ReceiptBuilding modules provide options to reorder DISCOUNT
  and SUBTOTAL lines or have dual SUBTOTAL lines

FANNIE CHANGES
* New table VendorBreakdowns for a single vendor SKU that's sold
  under separate UPCs. "Breakdowns" since this may mean opening
  a package and selling the items inside individually.
* Fixed a major bug in FannieSignage so it actually draws valid
  barcodes now.
* New setting for a patronage corrections department. Shifting
  sales from one member to another may need to use a different
  department than other corrections depending which departments
  are excluded when calculating patronage.
* Disable all item editor fields if login is required.
* New task for automatic download of Select invoices. Having multiple
  UNFI logins each with a different default account is the easiest
  approach if downloading both Select and UNFI automatically.
* New manual task for changing from monthly tables to partitioned archive.
* Highlight manufacturer prefix in item editor UPC. Clicking overlays
  a report of other items from same manufacturer.
* Item editor "Longform Info" retitled "Sign/Web Info"
* Manual entry purchase orders can now be saved and then re-opened again
  for further edits in the same interface.
* Connection management in FannieDB changed to avoid creating
  multiple connections.
* A database connection object is automatically inserted into FanniePage
  instances at runtime so it's always available.
* The HTML output on FannieReportPages is now non-horrible with tabs and
  newlines and such making the table structure human readable
* Only one <thead> tag is used in reports. Repeated headers appear as
  differently styled <tbody> tags.
* FannieTask can pass options and arugments at run time. Supports getopt
  style - e.g., FannieTask SomeTask -v --option=1
* Calendar plugin can subscribe to iCal formatted feeds

###  1.1.0-2015.02.09
This release of POS *will* automatically
migrate existing settings in ini.php into
the opdata.parameters table. This process
should be seamless but backing up your ini.php
file before updating wouldn't hurt.

This release of Fannie changes log location
and format. All logs now follow RFC 5424 (i.e., they
look a lot like syslog). By default, both php-errors.log
and queries.log are now written to debug_fannie.log.
All other messages are written to fannie.log. Task
classes should switch over automatically. The old-style
scripts will change the next time the cron webinterface
is submitted.

POS CHANGES
* New table SpecialDeptMap replaces previous setting
  of the same name. This setting did not fit in the
  structure of opdata.parameters. Migration occurs
  automatically here as well.
* New class CoreLocal provides access to session settings
  with referencing a global variable. Currently still
  interchangeable with $CORE_LOCAL. The latter may go
  away in the future.
* Scale driver supports Code-128 barcodes
* idEnforced and qttyEnforced can now be used on the same item
* Expanded unit-tests on house coupons
* Experimental support for Ingenico isc250 with serial,
  ethernet, or USB interface.
* Expanded use of touchscreen capable UI elements. Standardizing
  on placing keyboard key names inside [square brackets].
* CC Terminal driver now prints which state change mode it's using
  on startup. Driver also ignores screen change requests from POS
  when running in auto mode.
* Additional unit tests for pricemethods zero through four
* Unit test for plugins to avoid basic include-related errors
* Support for ini.json instead of ini.php. If both are present,
  ini.php takes precedent.
* New receipt setting for detailed vs simple list of amount(s) saved
* New receipt setting for showing numeric vs graphed local total
* Use tenders.ChangeMessage for change records associated with
  a given tender.
* Skip uploading card transaction info when Paycards is not enabled
* Suppress error messages when checking qualifications on an automatic
  coupon. If conditions are not met the coupon simply does not apply.

FANNIE CHANGES
* Table sorting included on batch list
* Table sorting on product list tool as well as
  simplified queries and advanced search integration
* Link correctly to receipts with a four digit employee number
  rather than interpretting value as a date
* Automatically create a vendorItems record for a product
  when one is missing but the vendor exists.
* New status check page for viewing but not editing items
* New meminfo.modified column to track date of last change
* Helper methods in FormLib for constructing common form html
  and common SQL clauses
* Added super department to item editor
* Chain super=>dept=>sub selects together more consistently
* ShelfAudit supports entering multiple counts for a single item
* Experimental support for loading data from PDFs (requires composer)
* New FannieLogger class implements PSR-3. By default failed queries
  and PHP notice/warning/error information is written to debug_fannie.log.
  All other log entries are written to fannie.log. Format follows
  RFC 5424.
* New FannieConfig class provides read access to config.php settings.
* SPINS reporting plugin updated for 2015 dates. Offset setting should be zero.
* Built-in version checks that read from github directly and suggest
  commands for applying udpates & troubleshooting.
* New tool for finding open ring transactions.
* Backend shrink entry tools
* Movement report breaks out refunds as separate line items from sales.
* Prioritize batch application so that the lowest price applies if
  multiple batches are in effect on the same item.
* Clone item button on item maintenance.
* New tool to import service scale item data based on DataGateWeight exports.
* Put bootstrap CSS files in <head> tag so menu loads quicker
* Usage report links on house coupons
* Use filter-as-you-type on department fields in item editor as well as vendor
* Autocomplete UPC fields numerically as well as searching brands & descriptions
* Batch "Print Signs" link selects better defaults.
* ZipCodeReport notices if warehouse is missing and adjusts options.
* Revised tool for mapping vendor SKUs to store PLUs. More visual, auditable.
* Item maintenance fields put into a table for more compact layout. The ExtraInfo
  module is unnecessary now but it will work in tandem with the base module
  if both are enabled.
* Movement report integration w/ advanced search.
* New interface for entering invoice or purchase order line by line. Uses autocomplete
  where feasible. Adds vendorItems entries as needed.

### 1.0.0-2014.12.04
This release features a major overhaul
of Fannie's user interface. The primary motivation
behind marking this 1.0.0 is to increase the odds
people read the release notes and aren't taken by
surprise with the new UI.

These changes are new since RC-1.0.0

General:
* Database structures are built using models rather than
  per-table PHP scripts. There's one mechanism for both
  creating and updating structures.
* Better support for unit-testing. Installation is now
  properly testable and can built a test environment on
  which to run additional tests.
* Loading sample data is similarly testable
* Integration with travis-ci to ensure tests are actually
  being run & passing
* New products.special_limit column for enforcing per-transaction
  limits rather than abusing specialquantity and only allowing
  limits on certain types of sales

Fannie Changes since RC-1.0.0
* Audit of product changes to ensure records are consistently
  added to prodUpdate when an item changes
* date-field CSS class automatically adds a date picker to the
  element. math-field CSS class will make +-*/ work in the
  field.
* Direct editing of vendor catalog items as well as ways to
  automatically create vendor catalog entries from existing
  items [in products].
* Added per-page documentation for various patronage calculation,
  recording, and disbursement tools
* Revised default menu options. Menu remains fully editable.

POS Changes since RC-1.0.0
* Fixed a bug where informational receipt lines were incorrectly
  merged together because of shared UPC '0'

These notes are from the release candidate

Fannie Changes:
* UI rewrite using Bootstrap. Screens are more consistent,
  give better feedback on AJAX operations, work better on
  varying screen sizes, and have some more modern web
  bells and whistles
* Embedded help. Every page features a "Help" button in the
  menu with information about that page.
* Menu is still editable but existing custom menus will NOT
  automatically migrate. Custom menus have to be re-built
  after upgrading.
* Increased push to normalize product-vendor relationships.
  Once products.default_vendor_id is set, edit fields are
  <select>s rather than free text
* Support for namespaces in FannieAPI. The default namespace
  \COREPOS\Fannie\API referes to fannie/classlib2.0. Namespaces
  are currently optional and duplicate classes exist in the
  global namespace.
* Addressed efficiency issues forcing large batches & shipping
  their items to the lanes
* MemberModule class constants specifying width for better auto
  stacking and arranging into rows
* Authentication Pages rewritten as FanniePage children
* Patronage calculation tools rewritten as FanniePage children
* Linea scanner support is built-in rather than manual extra
  due to updated licensing that allows inclusion
* Batch editor broken out into two separate pages for editing
  the list of batches & editing items in an individual batch.
  The individual pages are smaller and easier to follow.
* Shipping markup can be attached to vendors to factor into
  margin/cost/price calculations
* Optional support for composer. Versions of jquery & bootstrap
  installed via composer will be used if present instead of
  the versions included in Fannie's codebase.
* New plugin for syncing member email and names with Mailchimp
* Calendars plugin can generate iCal / vCalendar feeds
* Deprecate vendorContact table by including appropriate fields
  directly in the vendors table
* Fixed bugs in creating new dlog views when using the monthly
  tables method of archiving
* Updated URL detection so that a directory named "fannie"
  is no longer required

POS:
* Updated Sign&Pay support for linux after discovering an
  order of operations issue when testing in Ubuntu 14.04.
  Screen draws are now more consistent.
* Configuration is loaded from parameters table more consistenly
* Install page will detect, notify, and resolve discrepancies
  between ini.php and opdata.parameters to avoid confusion
  and different values for the same setting existing in parallel
* Setting storage location is indicated by hovering on inputs
  rather than awful color coding
* Receipt headers work correctly with and without an image on
  the first line. Headers starting with "nv" followed by a
  number will pull images stored in the printer's non-volatile
  memory.
* Added dtransactions.store_id on the lane side; the default
  is NULL. store_id can be set at the lane or assigned later
  at the server depending on preference
* Chopped old, unused functions out of ReceiptLib. Shortens
  the file a good bit.
* $CORE_LOCAL chargeSlip lines are used uniformly for store
  charge and integrated payment charge receipt slips rather
  than relying on certain information at particular receipt
  header indexes.
* Fixed the PP command for partial receipt
* Fixed an issue voiding open-ring refunds
* There is a driver module for the Ingenico iSC250 payment
  terminal but that is not finished yet.

DOCUMENTATION:
* Added section detailing ini.php vs opdata.parameters
* Added section with tips on markup for Bootstrap

### 0.9.17-2014.09.11
Fannie:
* Per-tax-rate reporting on General Day report
* Fixed all sample data except products
* Increased use of autocomplete via jQuery-ui
* Configurable charset with themeing
* mysqldump based syncing supports non-standard ports
* Updating record counter/progress on data imports
* Fixes to receipt lookup filters. OR and AND clauses
  did not all interact cleanly
* Restructured javascript to reduce duplication and
  keep track of what is included
* Wider, sortable results on item editor
* Dynamic page width. Center content area grows and shrinks
  while left and right margin remains static
* Use of jQuery-UI dialogs on item editor for quick
  vendor and like code creation
* Use fancybox to overlay information without leaving a page
* Comparison operators besides = for BasicModel. Documentation
  updated to explain usage.
* Add standardized header info to reports
* Site map listing all known pages with a brief description of
  what each one does.
* Prevent adding the same item to multiple concurrent batches
* Removed some old or unused functionality in fannie/src. Basic
  PHP requirement is now at least v5.2.1.
* Organized different Excel read/write scripts
* New Cashier report showing ring/cancel/void/refund metrics
* Fixed various notices that cause log noise. Probably plenty
  more to go.

Lane:
* Method for detecting lane and store number via IP address
* Better concurrency and locking in Mono implementation of
  ID Tech driver
* Configurable tender codes for integrated transactions
* Display login or locked screen depending if someone is logged
  in rather than always starting at the login screen
* New ItemNotFound API class for customizing behavior when
  a UPC does not exist
* New WICTL command gives WIC-elgible total
* Checks to avoid double form submission on integrated card
  success screen; attempts to minimize problems if double
  submission does manage to occur.
* New DebugLog table for "noisy" logging that doesn't belong
  in dtransactions
* Fixed issue where gift card transactions initiated by cashier
  could clear pending payment initiated by customer.
* Better restriction on EBT eligible amount & intergrated transactions
* Option to manage dtransactions.store_id at the lane level
* Logging of cashier sign in & out

### 0.9.16-2014.08.01
POS Changes:

End of transaction has been revised. localtemptrans
  is now cleared BEFORE attempting to print a receipt.
  This reduces the scope of printer and javascript
  errors significantly. All receipts are generated
  from localtranstoday eliminating duplicate code paths.
  Indexes on localtranstoday.emp_no and localtranstoday.trans_no
  are recommended.

  The underlying receipt settings remain the same but the
  user config interface has been updated. These are the old
  "New Receipt" settings and their corresponding "Receipt Type"
  settings:
    No  => In Order
    Yes => Grouped
    PHP => Modular

  The larger volume of data in localtranstoday compared
  to localtemptrans can introduce performance issues.
  The "Grouped" option may be quite slow depending on
  lane hardware and transaction volume. The default options
  for the "Modular" receipt should behave identically. The
  "In Order" receipt performs fine. Using "Modular" or
  "In Order" is recommended. Coaxing the DB to optimize
  the multilayered view monstrosity in "Grouped" is not
  a priority.
* Discount Types and Price Methods have been standardized.
  They do match the out of the box defaults for the most part
  with a new setting to support the "no discount on sale items"
  functionality while using the default price method zero.
  Checking usage of products.discounttype and products.pricemethod
  against the new standardized arrangement before deploying
  is a good idea.
* Complete overhaul of Void. Void the record as it is
  without semi-functional group logic that isn't compatible
  with anything else. Functionality shouldn't change much
  but the number of changes means it's worth watching for
  bugs.
* Helper methods to make writing config settings easier
  as well as making the code on those pages more readable.
  The new methods color code their output based on where
  the setting is being stored. Yellow means ini.php,
  blue means the parameters table, and green means both
  (yellow + blue = green). It's a step backwards,
  aesthetically, but useful information in trying to
  navigate the transition in where settings live.
* Bugfix when calculating age from birth date
* Rudimentary support for a 2nd browser window as customer
  facing display
* Accept open ring prices with decimals as well as without
* Generic manager-approved tender module
* Various fixes to being modular receipt in sync with
  preexisting behavior
* PostParser API class
* AR and Equity settings on the lane side
* Help text explaining what SpecialDept modules do

Fannie Changes:
* New unit test to examin all plugin files and check
  for stray output or duplicate function/class definitions
* Support for editing origin data and assigning many origins
  to a single product
* Added javascript related methods to MemberModule API class
* Added autocomplete to member search fields
* Implemented shelftags as FannieSignage classes
* Added ServiceScales table to manage Hobart scales with
  options to control which items go to which scale(s).
* More navigation buttons in Purchase Order tools
* Revised javascript to reduce duplication. There is now
  one version only of jQuery, one of jQuery-ui, etc
* Put coding standards into official documentation
* Utilize API method to generate joins between products
  and transaction data. Future-proofing in case those
  joins change in a multistore environment
* Removed a number of old, unused files from fannie/src/
* Batch option to take all items off sale immediately
* Bugfixes for SalesBatchTask and TransArchiveTask
* Option to have SQLManager throw Exceptions on failed queries
* Added error severities and user control over what level of
  error results in an email notification
* Cron interface bolds active tasks so they are easier to see.
  Non-API cron scripts are marked in red. There is no timeline
  to deprecate them yet.
* Added log tails directly to main install page.
* Fixed javascript issues in click-to-edit product list tool.
* Revised lane config editing with identical code for
  de-duplication and syncronization
* Theming options

### 0.9.15-2014.06.03
This release contains a change that probably
requires attention after updating. The configuration
for item modules in Fannie's item editor has changed
to give more control over what order modules appear
in and how they're initially drawn. The existing
configuration should automatically migrate to the
newer format but the order will most likely need
to be adjusted.

Fannie:
* Editing item subdepts fixed (@flathat)
* Improved HouseCoupon documentation (@flathat)
* Configurable departments and employee/lane numbering
  for member corrections
* File caching option in DataCache API class
* New tool to locate available PLU ranges
* Option to log stack traces on errors
* Open Book Financing plugin (may have some WFC-isms)
* Quantity-related bugfix in SPINS reporting
* Spun off mysqldump backup into a plugin
* New API class for building signage. New tool for
  extracting item data from various sources and
  feeding it into signage modules. Primarily accessed
  via advanced item search.
* JSON-RPC 2.0 webservices endpoint
* Some autocomplete options in the item editor to
  demonstrate webservices
* Fixed some discovery issues with unsafe plugin files
* New editor UI for origin data
* FannieReportPage "meta" option for colors

POS:
* New product search plugin for productUser (@flathat)
* Finished removing references to valutec tables in favor
  of PaycardTransactions. The efsnet tables are still written,
  if present, but are not required. PaycardTransactions is
  the primary source for that data.
* Fixed issues with "blank" columns and nullwrap. Using
  TransRecord::addRecord instead of TransRecord::addItem
  allows for standardization of blank values.
* Support for colored buttons on ID Tech screen
* Modular receipts - i.e., built from PHP modules instead of
  views - is now the default. Old options are still present.
  Terminology and explanation text revised and expanded in
  the configuration page.

### 0.9.14-2014.05.16
This release includes improved update capacity.

Fannie-side models are now capable of detecting
column type and correcting mismatches so reformatting
columns is possible now as well as adding new
columns. Increment, default value, and primary key
can also be detected and updated. I was a large
number of updates available after adding this
capability adjusting the width on integer and
character fields.

Fannie also includes an optional code update mechanism.
The giterate module monitors tags on the main github
repo to see when new releases are available and can
perform merges. The target audience is really end
users more than developers. It's currently set up
to just offer an update command that someone could
copy/paste. Having the server actually update itself
would require write-access on everything for the
webserver user.

Misc fannie stuff:
* Reduced usage of prodExtra
* Reduced usage of valutec tables
* Generic key/value storage via DataCache API class
* New task for transaction data archiving
* Updated UNFI invoice plugin to work with new website
* ChefTec export format for invoices/purchase orders

POS stuff:
* valutec tables are completely optional in favor of
  PaycardTransactions for gift transactions
* Use PaycardTransactions as primary data source
  for credit/debit/ebt transactions
* Use newer TransRecord::addRecord method extensively
  instead of TransRecord::addItem. Functionally
  identical but the code is more readable with the
  parameters labeled.
* Removed some obsolete files

###  0.9.13-2014-04-30
POS:
* Sig Capture "thank you" message for more
  responsive feeling terminals
* New API module for mapping variable weight UPCs
  to products.upc records
* Bugfix to reduce overwrites on memberID
* QuickMenus options specified by QuickLookups table
  in addition to old file-based method
* Tare weight prompt plugin (by @roberski)
* Monitor all lane=>server table copies and trigger
  standalone mode if any of them fail
* Enforce houseCoupon usage limits including current day
* Add starting date to house coupons
* Auto column on houseCoupons so it can be used in addition
  to or instead of a dedicated autoCoupons table
* Use products.formatted_name if present
* Use products.line_item_discountable to restrict line
  item discount usage by item
* Use standardized javascript for key events on
  <select> boxes for FF 23+ compatibility
* NewMagellan driver module for writing TCP streamed info
  to the parallel port
* PaycardsTransaction table to write unified records
  instead of having 3 efsnet tables and 3 valutec tables.
  Old tables are still written as well.
* Support for alternate labels on charge slips (by @flathat)

Fannie:
* Revisions and improvements to FannieReportPage contributed
  by @flathat
* Autolink report rows to reprint receipts
* FannieReportPage::format() method for adding markup separately
  from the fetch data stage or the render output stage
* Some basic unit testing to checkout for syntax errors and
  other major problems
* Search receipts for refunds & discounts
* New products field for brand, default vendor, line item discount,
  and an alternate/revised/formatted name. Edits on brand and vendor
  update both products and prodExtra. The latter will be deprecated
  in a future release.
* Write PHP errors to fannie/logs/php-errors.log similar to how POS
  does separate query and PHP logging
* Added transaction/commit/rollback support in SQLManager
* New stores table containing information about how to connect to
  other store databases. Editable via Fannie install/config pages.
  Pulling task adds a remote store's transaction records to the
  local store's transaction records. API functions to filter
  queries by store_id and present store drop-down option on reports.
* Finished deprecating SpecialOrderID, SpecialOrderContact,
  SpecialOrderNotes, and SpecialOrderStatus. The newer SpecialOrders
  table is used instead. The four legacy tables are still updated
  if present but are no longer created on a new install and can
  be safely deleted if all data has been migrated to SpecialOrders.
* FannieDispatch::go() updated to behave the same as
  FannieDispatch::conditionalExec()

### 0.9.12-2014.04.02
Fannie:
* Global "show menus" setting enforced in Pages
* New Product History report based on prodUpdate
* New Report on integrated card transactions
* New Report on items marked shrink/DDD
* SPINS plugin with proper settings, reporting task,
  and CLI options to regenerate older data
* New API class for writing Hobart Data Gate Weigh files
* Auto-discovery of available reports to generate a more
  complete listing on the reports index page
* Update custdata.ChargeOk when updating custdata.ChargeLimit

POS:
* Identify EBT cards by BIN#
* Integrated card "lookup" operation
* MercuryE2E support in the public release
* Use houseCoupons.description for screen/receipt display
* Lane-side shrink interface allowing optional reasons
* Check digit yes/no setting for both UPC and EAN
* Revised PHP-Receipt modules to better match the view version
* Fix for integrated gift card / sig capture compatibility

### 0.9.11-2014-03-19
This is mostly a POS release specifically
with integrated card processing related
features. Not much else of note but
a month is enough time to accumulate
a number of minor bugfixes.

POS:
* Support for electronic signature capture
  using ID Tech device. Available for
  integrated card transactions & store charge
  transactions.
* New integrated card option to prevent
  other tender types when card is present
* Status check option to verify result ofprevious
  integrated transaction attempts
* Optionally use memtype table on the lane
  instead of corresponding custdata columns for
  better normalization.
* Select-list of current, available house coupons
* lastRepeat session var for better management of
  multiple consecutive confirmation dialog
* new keydown/keyup JS for Firefox 24+ compatibility
  on <select> boxes. Currently only on product list.
* suspendedtoday view deprecated in favor of simply
  using suspended directly.
* Proper ID column on efsnetRequest to correctly and
  uniquely pair requests with responses.

Fannie:
* Updated SPINS task w/ new filenaming conventions
* Reporting on item order history via purchase order data
* Reporting on item weekly sales data
* Fixed vendor catalog browse tool to work correctly
  if vendor departments aren't present (common in small vendors)
* Vendor upload tool auto-fills brand if absent and provides
  an option to decide whether products.cost should be updated.
* New FileByEmail plugin for dealing with scanned documents
* Bugfix to take items off sale when deleting a batch
* Emailing sending & logging for loans/equity plugin

### 0.9.10-2014-02-20
* New margin-pricing tool fed by advanced
  search. Require new Task to calculate
  weekly sale percentages for the last quarter.
* A bit of internationalization using gettext
  to make some terminology more uniform. Nowhere
  near the entire project uses gettext though.
  It's an on-going, as needed refactor.
* New plugin for managing member loans and
  dividend-earning equity
* New plugin for generating automatic AR payments
  for staff (WFC uses this in conjunction with
  payroll-side deductions to pay participating
  staff's charge balance)
* New, more flexible task for tracking equity
  transactions (similar to newer AR task)
* Cost editable via Product List Reprot/tool
  with improved javascript to make editing
  faster.
* Specific setting to control whether pages
  display stack-traces on error
* Various bugfixes

### 0.9.9-2014-01-31
Fannie:
* Variety of install-related bugfixes for issues
  reported by chaploeb
* Collection of bugfixes provdied by nickgilla
* Tool for viewing item margins & department margins
  and previewing the effect of price changes.
  Margin calculations are currently naive rather
  than weighted.
* Updates to House Coupon Editor to support a
  description field. Now fully implemented on both
  front and back end albeit still an optional column.
* Updated, less-stupid javascript in the calendar plugin
  plus a new type of event with an attendence list
  attached.

Lane:
* New LoudLogins setting to control scale beeps on
  administrator logins
* New RepeatAgain session flag for using msgrepeat
  functionality repeatedly. This may merit another
  set of eyes and further refactoring. The general
  idea is to do one thing the first time you see
  an input and a different thing the second time.
  If multiple code sections trigger repeats, the
  current solution is a bit hairy.
* Generic electronic signature capture implementation.
  This is not tied into integrated credit cards at
  the moment. I'm not using this in production yet
  because the upstream IDTech driver is actually
  working better than my production driver with
  regard to bitmaps. The code's in place on my
  lanes and won't crash anything, but try it before
  you actually use it.
* An EBT receipt message module to print balance
  on customer receipts. This requires a corresponding
  update to MercuryE2E and that file still isn't
  distributed because of NDAs. Email me if you need it.
* New Member Status Toggle command MSTG
* Bugfix from flathat with receipt device configuration GUI.
* Bugfix for rounding errors in EBT FS Tender module.

### 0.9.8-2014-01-24
This is primarily a Fannie release.

Lane-related things:
* Documentation for Notifier API class
* Bugfix in tender report testing script
* Optional description column in houseCoupons
* Optional margin and salesCode columns in departments
  (see Fannie below)

Fannie:
FanniePage includes a new readinessCheck()
method for verifying any necessary prerequisites
have been met and offering advice to the user
if they have not. The goal is to eliminate pages
that do not work or [incorrectly] show nothing.

There's a bugfix (or at least sanity check) that
prevents FannieDispatch from attempting to invoke
a class named "index". The output that occurs when
that happens is woefully counterintuitive. It's not
at all obvious what went wrong without understanding
the underlying system.

There are MANY schema changes. In theory they are all
non-breaking and optional. The full discussion is here
and feedback is welcome:
https://github.com/CORE-POS/IS4C/issues/296

Tables/views that are deprecated completely have no
usage in the code. They can be safely deleted if desired.
These are deprecated completely:
* core_op.AdSalesDates
* core_op.batchPriority*
* core_op.batchMergeProd and core_op.batchMergeLC
* core_op.likeCodeView
* core_op.productMargin
* core_op.unfi_all, core_op.unfi_diff, core_op.unfi_all
* core_op.vendorLoadScripts

These tables/views are also no longer used in the upstream
code but may merit a double-check on local code bases to
verify there aren't local uses and/or that the replacement
views are listing correct balances:
* core_trans.newBalanceToday_cust has been replaced by
  core_trans.ar_live_balance for quite a while.
* core_trans.memIouToday is only used by newBalanceToday_cust
  and can be deleted if that view is no longer in use.
* core_trans.newBalanceStockToday_test has been replaced
  by core_trans.equity_live_balance.
* core_trans.stockSum_purch is only used by newBalanceStockToday_test

The following tables have been deprecated via updates to
other tables. The current code will still use these tables
if they are present and the relevant updates have not
been applied. Updating is encouraged but there's no
particular hurry.
* core_op.batchowner is no longer needed after updating core_op.batches.
* core_op.deptMargin is no longer needed after update core_op.departments
* core_op.deptSalesCodes is no longer needed after update core_op.departments
* core_op.memdefaults is no longer needed after update core_op.memtype
In all instances the update should automatically migrate
data from the deprecated table to the new column(s). Note that updating
the core_op.departments table will also update opdata.departments on
all connected lanes. This is generally desirable to avoid any potential
issues syncing tables later. The lane does not use the new columns
and is not affected by their presence or absense.

There's one remaining special case: the pairing core_trans.CashPerformDay
(view) and core_trans.CashPerformDay_cache (table) can be reduced
down to a single table named core_trans.CashPerformDay. The only
thing that uses this is the cashier performance report and it will
work with whatever table happens to be available. There's no update
at this time. The manual version would be:

DROP VIEW CashPerformDay;
CREATE TABLE CashPerformDay LIKE CashPerformDay_cache;
INSERT CashPerformDay SELECT * FROM CashPerformDay_cache;
DROP TABLE CashPerformDay_cache;

This is not at all necessary. The option is merely available if you
want to reduce the number of tables present for tidiness.

Finally, there's a new SpecialOrders table to eventually replace
a handful of existing special order related tables. I don't think
this affects anyone else, but see the linked issue if interested.

# 0.9.7-2014.01.17
TL;DR:
Be aware of these
https://github.com/CORE-POS/IS4C/issues/262#issuecomment-31839955
https://github.com/CORE-POS/IS4C/commit/45993ed5d74053b87e642f48920a8eaa1834bb26

Fannie:
* Vendor import bugfixes with checkdigits
  and required/optional columns. Improved
  documentation for vendor imports.
* New Advanced Item Search with bulk
  editing and sale/price batch options
* Shelftag bugfix for repeatedly deleting
  the same UPC
* BasicModel instance status tracking
  to detect whether the record needs to
  be updated in the database
* FannieReportPage refactored to avoid
  boilerplate code duplication in
  child class' preprocess() method
* FannieDispatch used with all class-based
  pages for automatic logging of user visits
  to different pages. Stack-trace custom
  error handling cleaned up & made optional.
* Fixed subdepartment selector in item editor
* Re-ordering autodetection to avoid pulling
  in class definitions for disabled plugins
* More options to check connection status
  Especially when push updates to lanes
* Column normalization options added to BasicModel
* Better protection against stray whitespace
  in config.php
* Improved output on sample data imports
POS:
* Price override no longer deletes zero records
  to avoid gaps in trans_id values
* Lots of integrated credit card bugfixes. Most
  relate to tighter tracking of terminal's state
  on the PHP side. Handling data from the driver
  on pages other than pos2.php is also better to
  avoid accidentally discarding messages from the
  terminal. Newer "direct" mode makes POS and
  terminal operations synchronous. Note the default
  behavior has not changed. To use direct mode,
  change SPH_SignAndPay_USB's auto_state_change
  property to false and recompile.
* New Notifer API class for displaying information
  on the right side of the screen below the scale
  weight.

SCHEMA:
* New saleCost column in vendorItems for
  temporary special prices. For the most part,
  no code should require this. The Advanced Item
  Search "vendor special" option will not work
  without it.
* Column renames in ar_history to standardize capitalization.
  If using MySQL, this is purely aesthetic as column
  names are not case-sensitive.
* Incrementing primay key columns pos_row_id (lane) and
  store_row_id (fannie) added to default installation schema.
  Updates on both side should be safe. Bear in mind that the
  Fannie update includes archives and may take a long time
  depending on format and how much data is present. Running
  this update at a time when it's OK if the database is busy
  for an hour is recommended.

### 0.9.6-2014.01.08
General Schema:
I've run the published updates for dtransactions on both the
lane and server adding auto_increment primary keys (pos_row_id
and store_row_id, respectively). Running these updates during off
hours is recommended. In theory no problems should result from
updating in the middle of live transactions but I have not actually
tried it. For planning purposes, be aware the server-side update
may take awhile. I have more archive data than most, but for
me adding the two columns to trans_archive.bigArchive took
roughly an hour.

Fannie:
* AuditLib API class and superDeptEmails table let item => email
  mapping be configured per location rather than hardcoded to
  WFC's situation. With audited permission classes, user edits
  to items or sales will dispatch email(s) to the people responsible
  for the items.
* Revised Receipt search with two date fields and tenders menu
  populated via the database table
* HouseCoupon editor plugin up to date with known minimum and
  discount types.
* More extensive logging of product changes via prodUpdate.
* Working class-based cron tasks.
* Tool for examing BADSCAN data and adding items to products
  using vendor data to identify the UPCs.
* Bugfixes aplenty

Lane:
* New TotalAction API class for hooking functionality onto
  each subtotal.
* AutoCoupon utilizing TotalAction to append a HouseCoupon
  onto a transaction automatically.
* store.css file loaded correctly from css directory
  for location-specific customizations
* number of lines to display on screen is configuration. Overriding
  baseHeight via store.css is likely required for a fixed size. In
  tests it starts at the default height (11 lines) and grows as more
  are appended.
* removed single opdata.memchargebalance reference both for simplification
  and reliability. The view is no longer required, and variability
  in custdata.ChargeLimit vs custdata.memDiscountLimit is handled better.
  Renaming a column has proved challenging but the code should cope with
  either schema.
* Bugfixes aplenty

### 0.9.5-2013.12.13
* Better string escaping for more reliable lane=>server data
  transfer
* PFC's updates folded back into main with settings where
  necessary for differentiation
* localtranstoday changed from a view to an indexed table
  and self-maintained by the lane code rather than relying
  on Fannie. Immediate schema update is NOT necessary; code
  will handle either a view or a table.
* Some intial inventory DB structures for comparing purchase
  orders against sales.
* Small Fannie bugfixes for reprint receipts, overshort cash
  counts, and editing house coupons.

### 0.9.4-2013.12.06
* Revised documentation for Fannie authentication. Sample data
  for user groups creates some default roles.
* Additional documentation for vendors including how they
  relate to products and how Fannie interacts with vendor
  data.
* Consistent use of FannieDB to connect to database. This
  gives more reliable behavior with different PHP mysql
  drivers that have differing policies on reusing connections.
* Adjusted menu CSS so mouse targets extend beyond popup menus
  and they don't disappear as easily
* Added idEnforced to item editor interface
* General reduction of code in the legacy directory and
  properly safe queries in the remainder

### 0.9.3-2013.11.27
Changes include:
* Removed and/or shifted into plugins many deprecated
  lane functions. Most notably there's now only one
  code path for tenders in PrehLib (the modular one)
* Fixed some report-related issues with mysqli (and mysql)
  with differing behavior connecting vs reconnecting to
  the server DB.
* Pointed a bunch of legacy Fannie code at newer plugins
  and revised most of the remainder to use prepared statements.
* Added models and a schema update page to the lanes.
* Updated doxygen

### 0.9.2-2013.11.15
Standardization and charting on reports. Deprecation
and cleanup on legacy code for SQL injection safety.
Introduces new column custdata.ChargeLimit and deprecates
custdata.MemDiscountLimit. Code maintains either or both
values if present but ChargeLimit is treated as authoritative.