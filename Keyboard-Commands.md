CORE Lane is typically used with a programmable keyboard that can bind several keystrokes to a single keypress. This page documents those keystrokes. By convention commands are shown with capital letters but they are not case sensitive. This list is *not* comprehensive and omits any commands the author does not fully understand. Plugins may provide additional commands.

### Items
Key in the numeric UPC or PLU, such as `4011`.

### Open Rings
Key in the price in cents followed by `DP` followed by the department number followed by zero. For example, a $1 open ring in department #1 is `100DP10`.

### Voids
Enter `VD` to void the currently selected item.

### Tare
To set a tare weight for a weighed item, enter the tare weight in hundredths of pounds followed by `TW`. Omitting the weight is identical to entering `1TW`.

### Store Charge Balance
Enter `BQ` to view the current customer's store charge balance.

### Clear
The clear command `CL` is generally used to cancel an action, dismiss an error dialog, go back a screen, etc.

### Comments
Add comments with `CM`. Any text after the command is added to the transaction as a comment, e.g. `CMThis is a comment`. Entering just `CM` on its own goes to a larger input screen that allows multi line comments.

### Tenders
Each tender has a two letter code - e.g., cash is `CA`, credit card is `CC`, coupon is `CP`, etc. To tender a specific amount, enter the amount in cents followed by the two letter code. A $1 cash tender would be `100CA`. Entering just the two letter code without an amount *may* prompt the cashier to continue using the current amount due. The command `TT` provides a list of tenders. Using this command requires an amount - e.g., `100TT` will present the cashier a list of available tender types and tender $1 using the selected type. The tender out command `TO` will attempt to finish the transaction without adding any additional lines. In most cases it's probably better to have cashiers enter `0CA`. The `IC` command will show all currently available house coupons rather than prompting to tender the current amount due as house coupon.

### Round Up
Enter `RU` to round up the transaction total to the next whole dollar. This adds an open ring to the defined donation department and is most commonly used for charity / fundraisers.

### End of Shift
Enter `ES` to add an end of shift record. Out of the box this record has no real effect but may be helpful in building certain types of custom tender reports.

### Lock
Enter `LOCK` to lock the screen. The screen can be unlocked by the cashier who locked it **or** any supervisor cashier.

### Members
Enter `ID` to search for a member. If the member's number is known, you can also enter the number followed by `ID` to skip the search step.

### Receipts
Enter `RP` during a transaction to toggle the receipt on or off for that transaction. Enter `RP` outside a transaction to reprint a receipt from an earlier transaction. To print a partial receipt in the middle of a transaction enter `PP`.

### The Star Key
The multiplier key, *, can be used a few different ways. To enter the same item twice, type `2*` followed by the UPC or scan an item. The multiplier can be used with weighed items as well and is one of the few places a decimal is required. Enter the weight in pounds followed by the multiplier key and the UPC - e.g., `1.5*4011`. The multiplier key can also be used to repeat the selected item - e.g., entering just `*3` will add three more of the selected item to the transaction. The multiplier key can also be used with open rings. This is useful primarily when dealing with a weighed item that needs to be open rung.

### Overriding Tax, Foodstamp, and Discount Settings
To alter the tax status of an item, type `1TN` then enter the UPC or scan an item. This will make the item tax-free if it is normally taxable or taxable if it is normally tax free. To alter the foodstamp status of an item, type `FN` then enter a UPC or scan an item. To alter an items discount-eligibility, type `DN` and then enter a UPC or scan an item. To alter the tax or foodstamp status of an item that has already been added to the transaction, select the item then enter `TFS` or press the tab key. Use this command repeatedly to walk through all possible tax and foodstamp options.

### Totaling
Enter `TL` to subtotal the transaction. Enter `FNTL` to get the foodstamp eligible subtotal. In some setups this is required before a foodstamp tender can be entered. Enter `TETL` to make the transaction as tax exempt.

### Resetting the scale
Enter `WAKEUP` to reset the scale if it isn't responding or shows a strange weight value.

### Refunds
To ring in a refund type `RF` and then enter an item UPC or scan an item. The `RF` prefix can also be used with open rings.

### Item Search
Enter `PV` to initiate a product search.

### Reversing a Transaction
Enter `UNDO` to reverse a transaction. This will create a new transaction that is the exact reverse of the original transaction. This command requires a supervisor password and is used mainly for correcting mistakes.

### Shrink
Enter `SK` or `DDD` to mark all items in the current transaction as shrink. This command will end the current transaction.

### Suspend, Resume, and Tender Reporting
Enter `MG` to get a menu that allows suspending a transaction, resuming a transaction, and printing a tender report.

### Logging Out
Enter `SO` to log out the current cashier. Enter `SS` to log out the current cashier but retain ownership of their drawer. This is only useful if there are two drawers. Use the `DDM` command to manage which cashier owns which drawer. With a single drawer this is unnecessary and the drawer belongs to whoever is currently logged in.

### No Sale
Enter `NS` for a no sale drawer operation.

### Cancel a Transaction
Enter `CN` to cancel the current transaction

### Adjust a Price
Enter `PO` to change the price of the currently selected item.
