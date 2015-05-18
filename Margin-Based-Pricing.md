CORE can calculate suggested retail pricing based on desired margin. This functionality requires a product's cost is entered in the system. Many margin-based pricing tools also require that a product corresponds to an item in a vendor catalog.

### How Margin Targets are Selected
CORE provides two tiers of margin targets. The higher priority is vendor-based. Vendor margin settings are located in Item Maintenance under Manage Vendors. A vendor's catalog can be subdivided into vendor-specific departments and margin targets can be assigned to each vendor-specific department. These do not need to correspond to CORE's own department hierarchy in any way and can be different for every vendor. This level of detail is most useful if the vendor provides its own categorization (e.g., UNFI does). 

![](http://docs.core-pos.com/i/Fannie___Manage_Vendors_Add-Dept.png)

To set a single margin target for all items from a given vendor, create a single vendor-specific department numbered one. Vendors have two additional, optional settings that can be used in calculating prices. Shipping is a percentage markup to adjust costs upwards and take shipping into account - i.e., the item's true cost is the cost listed in the catalog plus the shipping markup. Discount rate is the reverse and applies to situations where the store is actually paying less than the vendor's list cost for items (typically some sort of volume discount). In this case the true cost is the cost listed in the catalog minus the store's discount. If both adjustments are used, the discount rate applies first and the shipping markup second.

CORE's second margin tier is stored in CORE's own department hierarchy. Each CORE department can be assigned a margin target. This is a lower priority and applies to products that have not been assigned to a vendor or products whose assigned vendor does not have margin targets. Use Manage Departments under Item Maintenance to set margin targets for CORE departments.

![](http://docs.core-pos.com/i/Fannie-manage-depts-dept-margin.png)

### Single Item Margin
When viewing a single item in the Item Editor with the margin module enabled, CORE will list information about the department and vendor margin settings as applicable as well as the current margin. If the current price does not meet the target margin, CORE will also provide a suggested retail price. When the item's cost and/or price fields are adjusted, the margin information will also update automatically.

### Multi Item Margin
Viewing and adjusting margin-based prices on multiple items is currently heavily vendor oriented. Tools for this are found under Vendor Pricing in the Sales Batches menu. For reasons that are beyond the scope of this document, using the Recalculate SRPs option to make sure a given vendor's prices are up to date is a good first step. Ideally this extra step will be eliminated at some point in the future. With prices hopefully correct, proceed to the Create Price Change Batch option.

The Create Price Change Batch presents a few options on the first screen. Selecting a vendor is required; the next screen will show products from that vendor. The super department setting fill filter the products shown to just that super department's items. This is useful when different people are responsible for different sets of items or when a vendor catalog is simply very, very large. The third setting, Show All Items, defaults to No. This will omit all products where the current retail price **exactly matches** the margin-based suggested retail price. "No" is probably the better setting here in almost every case. Finally, the Shelf Tag Queues setting controls where shelf tag information is stored. Tag info is automatically allocated while working with this tool although tags can still alternately be printed via the batch editor.

![](http://docs.core-pos.com/i/Fannie_-_Create_Price_Change_Batch-1.png)

The next screen lists the selected items from the vendor along with their margin information. At the very top of this list is the name of the batch that's being edited in the background. Each item is listed with the current cost followed by any vendor-specific adjustments for shipping and/or discounts to give the adjusted or "true" cost of the item. This is followed by the current retail price and current margin as well as the suggested retail price and margin at the suggested price. Finally, the "Var" column indicates items that are intentionally off margin such as loss leaders or competitor price matches.

The item list is color coded. Items shown in red are at a lower margin than they would be at the SRP. Items shown in green are making margin at their current price. Items shown in white have been flagged as intentionally off margin. Clicking the plus icon on the right hand side of an item will add it to the price change batch with the specified SRP. Items that are in the batch change to blue. Clicking the minus icon on the right side of a blue row will remove the item from the price change batch and revert that row to its previous color.

![](http://docs.core-pos.com/i/Fannie_-_Create_Price_Change_Batch2.png)

When all desired items have been added, you can go directly to the price change batch by clicking the batch name at the top.

![](http://docs.core-pos.com/i/Fannie_-_Create_Price_Change_Batch-name.png)