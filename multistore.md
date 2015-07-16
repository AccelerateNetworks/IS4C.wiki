========================================
Multi-store database design
========================================
Working through scenarios and usages for shuttling
different types of data amongst stores. Kind of
thinking out loud.

========================================
Transactional data
========================================
Transaction data is generated at the lanes and in
a few edge cases on store servers. However, by
definition, transaction data generated at one
store will not ever conflict with transaction data
generated at another store.

Options:
* A store server periodically pushes transaction
  data to N other stores where N is between 1 and
  the total number of stores in the organization
* A store server periodically pulls transaction
  data from N other stores where N is between 1 and
  the total number of stores in the organization.

This could effectively be a mesh where each store server
[eventually] contains all transaction data for all stores.
Otherwise, the architecture could designate a specific
master/HQ server that collects all transaction data
from all stores. Push/pull probably does not matter all
that much.

========================================
Operational data
========================================
Operational data is persistent and may be edited
at an organization or store level. Multi-master SQL
replication is likely not a good option beyond 2 store
nodes (if even then). Key collisions are difficult to
manage and cleanup after replication errors result in
questionable synchronization.

Unlike transaction data, I don't think there's a single
solution here. Different tables very likely merit 
different approaches depending how often they change
and whether data needs to vary per store.

Options:
* In a given table, one record exists for each store.
  * Positives:
    * Minimal collisions. Changes made at one store should
      not conflict with changes made at another store
    * Syncable. Each store is authoritative for its own
      records. If there is ever any doubt about the correct
      value for a given store, all stores can reload the value
      from that store server.
    * Completely network-resilient. Losing communication with
      other stores is merely a nuisance and does not corrupt
      data or halt operations.
    * Directly modifying the table in SQL does not add extra problems
  * Negatives:
    * Generates large tables at scale with lots of duplication
    * Updates are expensive. Each store must push a change to
      every other store (or each store must pull periodically
      from every other store).
    * Consistency is a challenge. If two stores update a given
      logical object (same item, same cashier, etc), the object
      is simply incosistent whether intentionally or not. Allowing
      an "update all stores" mechanism breaks the no-collision
      model. Two stores issuing an "update all" request simultaneously
      could create difficult/impossible to resolve inconsistencies.
      Auditing for unexpected inconsistencies would have to happen
      and be resolved at a per-store level.
* In a given table, only one record exists for each logical item
  (e.g. item, cashier, etc). This table is only editable at a 
  single store (i.e., master/HQ).
  * Positives:
    * No collisions. All edits take place via master/HQ server.
    * Syncable. The master/HQ table can always be copied down
      to a store or lane and the fresh copy is guaranteed correct.
    * Table size is minimal regardless of scale
    * Consistency is easy to enforce
    * Directly modifying the table in SQL does not add extra problems
  * Negatives:
    * Editing goes away in a network outage. Stores could edit
      their local copy of the data in a pinch, but once HQ comes
      back online and resyncing any local edits would be
      overwritten
    * Consistency is mandatory. There is no mechanism for any
      data to vary on a per-store basis.
* In a given table, HQ maintains one record for each store (including
  itself). The other stores have two records in the table (theirs plus
  HQ). HQ may edit all records; stores may edit their own records 
  and *request* updates to their own records at HQ.
  * Positives:
    * Minimal collisions while allowing store-specific records.
    * Syncable. HQ maintains the authoritative copy of each record.
    * Consistency can be monitored and fixed from HQ.
    * Allows store-level variations
    * Possibly more network resilient if a store queues change 
      requests and submits them to HQ once connectivity is restored.
  * Negatives:
    * Sending change requests to HQ could be relatively slow. It would
      probably have to be one record at a time.
    * HQ would have to review store-level changes periodically.
    * Change requests would likely get lost/dropped occasionally at scale.
    * Complicated to implement and ensure change requests get queued / sent
      properly
    * Requires an entirely different editing interface at HQ to deal
      with editing multiple records per logical object.
* Build a whole REST API in front of the table. All requests to add, view, or
  update an object are brokered through the API. Editing interfaces do not 
  ever query the table in the database directly.
    * Positives:
      * Protects us from what we don't know. Walling the database off on the
        other side of the API means we can make architecture revisions
        without changing any code that interacts with the public side of the
        API.
      * Decoupling dependencies is never a bad idea. This feels like a really
        smart approach.
      * Versioning the API could be incredibly useful in adding features without
        updating every last piece of legacy code. GET /api/v1/item/4011 might
        return something different than GET /api/v2/item/4011
    * Negatives:
      * Insanely complicated - as in re-write every aspect of Fannie that 
        interacts with this table.
      * Doesn't actually solve any multi-store data management issues; it just
        hides those problems on the other side of the API. It's the "toss
        everything in the closet" method of cleaning the house.

========================================
Conclusions
========================================
Membership is the most straightforward piece of data. Membership **must** be centrally managed - at least amongst any set of stores sharing the same set of members. The challenges here are strictly operational stuff, not data design. Users at the store level that want to manage member data need access to [organizational] HQ *or* need to submit some kind of request to staff at HQ.

Products are the least straightforward in that some degree of store-level variation is pretty much guaranteed and the exact level of centralized management could also vary with size. I think it would be reasonable to focus on a heavily centralized model first where items are edited primarily at HQ but with one record per item per store to allow per-store overrides. Users would interact with HQ - even when editing a store specific product record - and data would flow strictly one direction from HQ down to stores.

The other big product-related piece is batches. Exporting and importing batches should be extremely robust. In the de-centralized model, store servers would be set up like current single store operation while the organizational HQ could distribute both regular and sale price batches to stores with the individual stores responsible for applying those batches. If fully centralized and fully de-centralized models are both supported, it should be possible to setup more hybrid arrangements by combining the two models in different ways.

I think more-or-less all other operational data (excepting members) should follow the same path as products. If products are managed at HQ, then so are cashiers, departments, tenders, etc. If products are managed at the store level, then so are cashiers, departments, tenders, etc. The upside as I see it is the users are always interacting with the same backend server. Asking users to interact with an HQ server for some operations and their local server for others (and keep track of which is which) seems unreasonable and error prone.

========================================
Proposed Solution
========================================
One store server must be designated HQ.

Transaction data syncs between store servers via a push or pull mechanism however the user wishes to configure it. At minimum, all transaction data must get to the HQ server.

Members will be edited at HQ. Member-related tables will have one record per logical object (account, person, etc) and tables will periodically sync out to non-HQ store servers. Editing will not work during a network outage. The MemberREST API class will be configurable so a user can browse pages on a local, non-HQ server but any changes are sent to the remote, HQ server instead.

For all other operational data, store servers may operate in HQ mode or local mode. In HQ mode, all users interact with the HQ server and make edits in the HQ database. Data will be synced periodically from HQ to other store servers. Syncing is primarily for redundancy. In the event of a network outage, edits may be made using the local store server but these changes will not be preserved when connectivity to HQ is restored. On the other hand, in local mode all users interact with the local store server and make edits in its database. HQ never syncs non-member data to other stores in local mode. Any centralized changes will be distributed as batches that local staff at each store must apply. A more generic batch system that handles many tables may be required.

In either mode, individual tables may or may not support store-specific records.

Table | Store-Specific Records | Deprecate | Needs Changes | Notes
------|------------------------|-----------|---------------|--------
CustomerAccountSuspensions | No | | | Member-related
CustomerAccounts | No | | | Member-related
CustomerNotifications | No | | | Member-related
Customers | No | | | Member-related
Floor Sections | Yes | | | Inherently store specific
HouseVirtualCoupons | No | | | Member-related
IgnoredBarcodes | No | | | 
MasterSuperDepts | ? | | |
PriceRuleTypes | No | | |
PriceRules | No | | |
ProdCostHistory | Yes | | |
ProductOriginsMap | Yes | | X |
PurchaseOrder | Yes | | X |
PurchaseOrderItems | No | | |
PurchaseOrderSummary | Yes | | X |
ServiceScaleItemMap | No | | |
ServiceScales | Yes | | X |
ShelfTagQueues | ? | | |
SpecialDeptMap | ? | | |
Stores | Yes | | | Inherently store specific
VendorBreakdowns | ? | | |
autoCoupons | No | X | |
batchBarcodes | No | | |
batchCutPaste | No | | |
batchList | No | | |
batchMergeTable | No | | |
batchType | No | | |
batches | Junction | | |
cronBackup | No | | |
customReceipt | Yes | | X |
customReports | No | | |
dateRestrict | Yes | | X |
departments | ? | | |
disableCoupon | No | | |
employees | Junction | | X |
houseCouponItems | No | | |
houseCoupons | ? | | |
likeCodes | ? | | |
memContact | No | | | Member related
memContactPrefs | No | | | Member related
memDates | No | | | Member related
memberCards | No | | | Member related
memberNotes | No | | | Member related
meminfo | No | | | Member related
memtype | No | | | Member related
originCountry | No | | |
originCustomRegion | No | | |
originStateProv | No | | |
origins | No | | |
parameters | Yes | | |
patronage | No | | | Member related
prodDepartmentHistory | Yes | | |
prodExtra | No | X | |
prodFlags | No | | |
prodPhysicalLocation | Yes | | X |
prodPriceHistory | Yes | | |
prodUpdate | Yes | | |
productBackup | Yes | | |
productUser | ? | | |
products | Yes | | |
reasoncodes | No | | | Member related
scaleItems | ? | | | 
shelftags | ? | | |
subdepts | ? | | |
superDeptEmails | ? | | |
superDeptNames | ? | | |
superMinIdView | ? | | |
superdepts | ? | | |
suspension_history | No | | | Member related
suspensions | No | | | Member related
taxrates | ? | | |
tenders | ? | | |
upcLike | ? | | |
usageStats | No | | |
vendorContact | ? | | |
vendorDeliveries | ? | | |
vendorDepartments | ? | | |
vendorItems | ? | | |
vendorSKUtoPLU | ? | | |
vendorSRPs | ? | | |
vendors | ? | | |