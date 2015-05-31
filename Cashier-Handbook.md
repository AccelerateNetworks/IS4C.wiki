### Table of contents
- [[Sign In / Sign Out / Lock|Cashier-Handbook#sign-in--sign-out--lock]]
- [[The Lane Interface|Cashier-Handbook#the-lane-interface]]
- [[Scanning / Item Entry|Cashier-Handbook#scanning--item-entry]]
- [[Membership Functions|Cashier-Handbook#membership-functions]]
- [[Transaction Operations|Cashier-Handbook#transaction-operations]]
- [[Hardware Components|Cashier-Handbook#hardware-components]]
- [[Troubleshooting Issues|Cashier-Handbook#troubleshooting-issues]]

### Sign In / Sign Out / Lock
![](http://docs.core-pos.com/i/Lane_Signin.png)
- All register functions require that a unique cashier password be entered first.  All entries made on a lane are tied to the employee number associated with this login.
- __Permissions__ There are 2 levels of permissions for all register functions.
  - __Cashier__ logins are allowed to do basic cashiering functions such as ring in items and accept tenders
  - __Manager__ logins are required for any operation that is designated as admin-only.  These functions are configurable via the Lane Installer Interface and may include cancels, suspend/resumes, printing of tender reports, issuing refunds, applying line-item discounts, or voiding above a specified dollar amount.
- __Training Mode__ may be used for training/testing purposes.  The POS _will_ record activity under training mode _however_ all transactions rung under training mode will be ignored by ALL reports, and tender reports.  Additionally, Attempts made to authorize payment cards while signed into training mode will result in an error.
  - To access training mode sign in using the password __9999__
  - Please Note: The CASHIER will display "Training Mode" and the top of the screen will display a red bar indicating that the lane is logged in to training mode.  This is a visual alert to cashiers to prevent accidentally ringing out actual customers while logged into training mode.
![](http://docs.core-pos.com/i/Lane_training-mode.png)
- __Lock__ Any time a cashier steps away from a register for any reason they should be using the `LOCK` function to lock their screen.  This is a basic security precaution and should be a part of any cashier training program.
![](http://docs.core-pos.com/i/Lane_Lock.png)
  - To unlock the screen upon returning to the register, simply re-enter your cashier password.
  - Cashiers with Manager-level permissions have the ability to unlock ANY cashiers screen.  Non-manager cashiers do not have this capability.
- __Sign Out__ While practice varies from store to store, the intention is that cashiers sign out of their lane only once, at the end of their shift (or possibly on their lunch break as well).  To sign out use the `SIGN OUT` function.  Often this is performed by holding `SHIFT` + `LOCK`.

### The Lane Interface

#### Header
![](http://docs.core-pos.com/i/Lane_header.png)
- __Input Box__ is where the magic happens.  All register functions are entered via the Input Box.  This is also where cashiers can see what they are typing.
- __Lane Status Indicator__ - Indicates one of 3 states the lane might be in:
  - Green = Online.  The lane is online and communicating with the POS server.  Hooray!
  - Red = Standalone.  Standalone means that the lane is _not_ communicating with the server for some reason.  This in itself is not cause for alarm, CORE-POS is designed to be able to run in standalone mode with little affect to functionality.  If a lane does stay in standalone mode for an extended period the cashier should alert a supervisor, IT staff, or support provider.
  - Blue = Training mode. 
- __Receipt status__ indicates whether receipt printing is enabled for the current transaction or not.  To toggle receipt printing you can hit the `RECEIPT TOGGLE` (or `REPRINT` during a transaction).  The icon will look like this if receipt printing is disabled: ![](http://docs.core-pos.com/i/Lane_no-receipt.png)
- __Card Readiness__ indicates integrated card processing is enabled.  The Icon will get a green border when there is a card being swiped
- __Date & Time__ no explanation needed.  Is there?
- Scale Box indicates the weight being sent by the scale device
- __Terminal State Notifier__ Pertains only to integrated card processing.  When enabled, this box will display for the cashier the current state of the PIN Pad.  Slide Card, Select Card Type, Cash Back, or Ready.  When the box turns green and says Ready then the cashier may proceed with tendering out the transaction to the card.
- __Member Info__ (Blueline) Will display the customer name, number and any other details after a member (or non-member) number has been entered into the transaction.
- __Cashier__ displays the name of the currently logged in cashier.  This is the cashier who will be associated with any transactions being rung through the register.

#### The Transaction List
![](http://docs.core-pos.com/i/Lane_transaction-list_letters.png)
- Letter codes
  - __F__ = Foodstampable
  - __T__ = Taxable
  - __VD__ = Voided
  - __R__ = Refunded

#### Footer Boxes
The footerboxes are configurable and can vary from store to store, but these are the default footerboxes and what they indicate:
![](http://docs.core-pos.com/i/Lane_footerboxes.png)
- __Could Have Saved / You Saved__ displays the total savings to the shopper from sale items, discounts, manufacturers coupons, etc.  "Could have saved" applies to member-only sale item purchased by a non-member, i.e. "If you were a member you could have saved $X.XX"
- __XX% Discount__ Lies dormant until member number has been entered or a transaction-wide discount has been applied, at which point it updates to display the percentage of the transaction-wide discount and the dollar amount
- __Mbr Special__ total savings from member-only sales
- __Special__ total savings from everyone sales
- __Amount Due__ displays the running total for the entire transaction.  Can alternately display the Foodstampable subtotal.

Available via CORE Plugin
- __Foodstamp Total__ displays a running Foodstampable subtotal, without having to hit `EBT SUBTOTAL`.

### Scanning / Item Entry
- __Scanning items__ Items can be pushed or dragged across the front of the scannerscale in _almost_ any orientation to be scanned.  Avoind lifting items up off the counter surface as this can lead to repetitive stress injuries.  The POS will emit a single "beep" upon successfully grabbing the barcode and adding it to the transaction list.
![](http://docs.core-pos.com/i/scannerscale_barcode-scanning.png)
- __Multiple Items__ Use the `@` button to ring in multiples of the same item. eg. `3` `@` `<<SCANNED BARCODE>>' will add 3 of the scanned item to the transaction.  Using the `@` button will add the multiple to a single line.
![](http://docs.core-pos.com/i/Lane_Ring-multiples.png)
  - `REPEAT` Will re-enter the last item rung into the transaction.  `REPEAT` may be used--ahem--repeatedly.  Each item entered using the `REPEAT` button will appear on its own line in the transaction list.
- __Weighing items__ Place items in the center of the scale platter (the horizontal surface of the scannerscale) and enter the PLU for the item followed by `[ENTER]`.
  - Make sure that the item is completely on the scale platter.
  - Make sure that nothing else is also on the scale platter (like your thumb!)
  - For weighing large items or oddly shaped items:
  ![](http://docs.core-pos.com/i/scannerscale_large-item-weighing.png)
  - If a weighed PLU is entered but nothing is on the scale the resister will prompt you to place the item on the scale.  The item will automatically be added to the transaction as soon as a weight is registered.
  ![](http://docs.core-pos.com/i/Lane_scale-no-weight.png)
- __Entering a Tare Weight__ Primarily for bulk or deli items, to subtract the weight of the container from the weight that the scale reports.
  - `45` `TARE` where `45` is the tare weight to be subtracted.  Tare weights are in hundredths of a pound, so a tare weight of 1.5 pounds would be entered as `150` `TARE`.  A tare weight of 0.01 pounds would be entered as `1` `TARE`.
  ![](http://docs.core-pos.com/i/Lane_tare-weight.png)
- __Searching for items__ CORE-POS eliminates the need for cumbersome, painful-to-maintain flip-books by allowing the cashiers to search for PLU'd items by name.  To search for an item simply press the `SEARCH` button.  
![](http://docs.core-pos.com/i/Lane_Search-box.png)

Now you can enter in the name or part of the name of the item you are looking for.  Helpful tip:  Search for less, not more.  Due to variation in item descriptions you may inadvertantly filter out the particular item you are looking for.  e.g. Search for "MELON", not "WATERMELON", not "MELONS".
![](http://docs.core-pos.com/i/Lane_Search-results.png)
- __Voiding items__ Voiding means to remove an item from the transaction list.  To void the last item rung in you can simply press the `VOID` button.  To void any other item, use your UP and DOWN arrow keys to select the item, once highlighted, press `VOID`
- __Refunding items__ A refund is a return of a previously purchased item for cashback or credit.  To refund any item press the `REFUND` button and then scan or ring in the item to be refunded.  You will be presented with a prompt asking for a reason for the refund.  Use the UP or DOWN arrow keys to select the reason and hit `[ENTER]`
![](http://docs.core-pos.com/i/Lane_refund-options.png)
  - Available refund reasons include: Overcharge, Spoiled, Did not like, Did not need, Other
  - Refund reason "Other".  Cashiers may enter any additional refund reason by selecting "Other" from the list of options and typing in a brief explanation.  Hit `[ENTER]` to finish and add the refund to the transaction list.
  ![](http://docs.core-pos.com/i/Lane_refund-other.png)
  - Once the refund has been applied to the transaction list it will look like this:
  ![](http://docs.core-pos.com/i/Lane_refund-result.png)
- __Price Check__ is used to verify the price of an item _without_ immediately adding it to the transaction.  Hit the `PRICE CHECK` button to use.  Scan an item or enter a PLU to check the price.
![](http://docs.core-pos.com/i/Lane_price-check.png)
  - After price check your options are:
    - `[CLEAR]` to return to the transaction
    - `[ENTER]` to add the item to the current transaction and then return to the transaction
    - Scan another item to do more price checks
- __Manually Entering Items__
  - In some cases you may need to hand-enter a weight for an item.  In this rare circumstance, you must use the decimal point `.` button while entering the weight.
    - ex. `1.23``@``2002``[ENTER]` Would ring in 1.23 lbs. of PLU 2002, whatever that may be.
  - `<< UPC >>` `[ENTER]` If a barcode doesn't scan for any reason you can hand-enter the UPC in the input box, followed by the `[ENTER]` button.  Remember!  Always ignore the final UPC digit in any hand-entry of barcodes, anywhere in the POS.
  ![](http://docs.core-pos.com/i/UPC-no-checkdigit.png)
- __Price Overrides__ adjust the price of an item already rung into the transaction.  Requires a manager login.  
  - To override a POS price, use the UP and DOWN arrows to select the item from the transaction to override.  Press the `PRICE OVER` button.  Enter a managers login.  Now enter the shelf price and hit `[ENTER]`
  ![](http://docs.core-pos.com/i/Lane_Price-override.png)

### Membership Functions
_Every_ transaction in CORE-POS requires that a member number be entered _before_ the transaction can be subtotaled.  This is true even for non-members.  They just get their own non-member number. 

For non-members you can simply hit the `NON MEM` button on the register keyboard.

There are 3 primary ways to enter a member number:
- `<<Member #>>` `MEMBER` button
- Scan a member card with a barcode
- `MEMBER` button, search by last name
![](http://docs.core-pos.com/i/Lane_member-search.png)
  - You may enter a member number here, or a search term.
    - ex. `SMITH`, `SMI`, or `1234`
  - The next screen will display the results of your search.  Use the UP and DOWN arrows to select the correct member name and number, hit `[ENTER]` to select.
  ![](http://docs.core-pos.com/i/Lane_member-search-results.png)
  - In cases where there is more than one person associated with a member number the register will display all the names associated with that member number
  ![](http://docs.core-pos.com/i/Lane_member-verify.png)

If no member number has been entered the register will alert the cashier for the member number when they try to tender out a payment method.

![](http://docs.core-pos.com/i/Lane_no-member-number.png)
- Hit `SUBTOTAL` to proceed to the member number entry form



### Transaction Operations
- __Coupons__ Coupons are a way to decrease the amount due, and as such they are treated by CORE-POS as a tender type.  In other words, a method of payment.
  - __Manufacturers Coupons__ are any coupons for savings on packaged items you sell.  These come printed with scannable barcodes and the savings will automatically apply to the relevant items.  
    - Manufacturers Coupons can be scanned at any point in the transaction _after_ the relevant item has been added to the transaction list.  This functionality differs from most other tender types, which require subtotaling first.
    - If a coupon is scanned for which no relevant items currently exist in the transaction you will receive an error message.  
    ![](http://docs.core-pos.com/i/Lane_Coupon-product-not-found.png)
    - A coupon cannot be applied more times than is allowed based on the relevant items in the transaction, an error message will alert the cashier when this is attempted
    ![](http://docs.core-pos.com/i/Lane_Coupon-already-applied.png)
    - Certain Manufacturers coupons only apply to multiples of the same item or item family.  The POS will alert the cashier if the requirements for the coupon have not yet been met.  For example, a coupon which applies $1.00 in saving when 3 of an item are purchased:
    ![](http://docs.core-pos.com/i/Lane_Coupon-requires-3-items.png)
  - __Manual Coupons__ are similar to Manufacturers Coupons, but must be hand-entered.  The most likely scenario for using a Manual Coupon would be a cashier is handed a Manufacturers Coupon that doesn't scan for some reason.  Either because the barcode is damaged/unreadable, or it is invalid (this happens with roughly 5% of all manufacturers coupons).
    - Entering a Manual Coupon requires first subtotaling the transaction by hitting `SUBTOTAL`, or by [[entering the member number|Cashier-Handbook#membership-functions]], or hitting `NON MEM` for non-member shoppers.
    - To apply a Manual Coupon enter the coupon amount and hit the `COUPON` button
      - ex. `150` `COUPON` to apply a $1.50 Manual Coupon
  - __House Coupons__ are similar to manufacturers coupons but they are redeemable _only_ in your store.  They are created by the POS and may have either scannable barcode, PLUs, or neither.
    - To view a list of available House Coupons hit the `HOUSE COUPON` button.
    ![](http://docs.core-pos.com/i/Lane_House-coupon-menu.png)
- __Tendering a transaction__ All dollar amount entered into the POS are entered as pennies.  In other words, _never_ use the decimal point `.` when entering in a tender amount.  Ex. `1000` `CASH` would tender out $10.00 in cash, `5` `CASH` would tender out $0.05 in cash.
A negative tender, as in the case of a refund, can be entered by pressing the appropriate tender key, with no amount preceding it.
  - __Tender Menu__ in some cases, there will not be a dedicated keyboard button for every tender type, to use any of these additional tender types you may use the `TENDER MENU` button if available.  If the tender amount is _not_ for exact change you must enter the tender amount before pressing the `TENDER MENU` button
  ![](http://docs.core-pos.com/i/Lane_Tender-menu.png)
  - __Cash__
    - Entering any tender requires first subtotaling the transaction by hitting `SUBTOTAL`, or by [[entering the member number|Cashier-Handbook#membership-functions]], or hitting `NON MEM` for non-member shoppers.
    - To apply a Cash tender enter the amount of cash given and hit the `CASH` button, alternatively, you can simply hit the `CASH` button to tender the transaction for exact change
      - ex. `2000` `CASH` to apply a $20.00 Cash tender
      - ex. `CASH` to tender for exact change
  - __Checks__ _IMPORTANT:_ Check acceptance policies vary from store to store.  Please study and abide by the check acceptance policy at your store.
    - Entering a Check tender requires first subtotaling the transaction by hitting `SUBTOTAL`, or by [[entering the member number|Cashier-Handbook#membership-functions]], or hitting `NON MEM` for non-member shoppers.
    - To apply a Check tender enter the check amount and hit the `COUPON` button, alternatively, you can simply hit the `CHECK` button to tender the transaction for exact change
      - ex. `2384` `CHECK` to apply a $23.84 Check tender
      - ex. `CHECK` to tender for exact change
      ![](http://docs.core-pos.com/i/Lane_Check-no-tender.png)
    - Check Acceptance Guidelines: A valid check __must__ contain all of the following:
      - Todays Date
      - The numeric check value and the hand-written check value must match
      - A signature
      - Phone Number and/or Drivers License ID - Not strictly necessary but its always a good practice.  In the event of a bad check.
    - Cashback.  If your store offers cashback on checks you may tender these by entering the total amount of the check, including cashback, before hitting the `CHECK` button.  Do not use the `CHECK` button with no amount in this case, cashback on checks must be hand-entered.
    - Endorsing / Franking.  In most cases checks get endorsed at the point-of-purchase.  This imprints each check with a datetime stamp, transaction ID, and amounts, as well as bank info useful when making bank deposits.  Endorsement at the point-of-purchase also means that customer funds availability is assessed from the time the purchase was made.  And not a day or two later when the bank deposit happens.  
      - The register will prompt you to insert the check into the receipt printer.  Press `[ENTER]` when the check is in place.  The printer will snatch up the check, and endorse it.  Removing the check from the top of the printer will cause the receipt to print, and the draw to open if cashback is entered.
      - Proper check alignment:
      ![](http://docs.core-pos.com/i/Printer_Check-endorse-align.png)
      - The register prompt:
      ![](http://docs.core-pos.com/i/Lane_Checks-insert.png)
    - Checkwriting restrictions.  Certain check-acceptance policies prohibit non-members, or individuals with bad-check outstanding, from using personal checks at the register.  In these cases you will be given a message with the reason why the check tender has been prevented.
    ![](http://docs.core-pos.com/i/Lane_Checks-non-members.png)
  - __EBT / SNAP / Foodstamps__  Before a foodstamp tender can be accepted the cashier must first use the EBT Subtotal function to get a subototal for only the items in the transaction that are foodstamp-eligible.
    - Use the `EBT TOTAL` button to get the subtotal for the foodstampable portion of the transaction.  The POS will prompt to select whether the benefits are EBT Food or EBT Cash.
    ![](http://docs.core-pos.com/i/Lane_EBT-select.png)
    - After selecting Food or Cash, you will be returned to the transaction list, the Amt Due footerbox now displays the foodstamp-eligible subtotal.
![](http://docs.core-pos.com/i/Lane_EBT-subtotal.png)
    - To apply an EBT tender enter the amount and hit the `EBT` button, alternatively, you can simply hit the `EBT` button to tender the transaction for exact change
      - ex. `2493` `EBT` to apply a $24.93 Check tender
      - ex. `EBT` to tender for exact change
    ![](http://docs.core-pos.com/i/Lane_EBT-no-amount.png)
  - __External Card Processing__
  - __Integrated Card Processing__
- __Canceling a transaction__ requires a managers password.  Make sure this is really what you want to do.  Cancelled transactions cannot be un-cancelled.
- __Suspending a transaction__ allows you to "pause" a transaction at any point to be resumed at a later time, or at a different cash register.  Useful when customers left their wallet in the car, or at home.  Or if a customer needs to grab a few more items, you can suspend and proceed with ringing out other customers until they return.
  - The suspend function is available via the Managers Menu, hit the `MGR MENU` button.  Use the DOWN arrow to select "Suspend Transaction" from the menu, and hit `[ENTER]`.  This will cause a suspended transaction receipt to print out of the printer and immediately starts a new transaction.  Keep the receipt with the customers groceries, it has info that can be useful when it come time to resume the transaction.
- __Resuming a transaction__ is available via the Managers Menu.  Selecting this menu option will result in a selection menu.  Use the UP and DOWN arrows to select the transaction to resume based on the transaction ID number, or the subtotal.
![](http://docs.core-pos.com/i/Lane_Resume-transaction.png)
- __Printing Tender Report__ is available via the managers menu.  Depending on cash-handling and accountability procedures at your store, tender reports may be configured to report on all transaction rung on this till, or all transactions rung by the currently logged-in cashier, or even all transactions rung on this till by the currently logged in cashier.  Standard shift-change procedure includes running your own tender report when you are done with your shift.  The tender report contains all necessary totals for counting down your till. 


### Hardware Components
- __Printer__
  - Loading / replacing paper roll
  ![](http://docs.core-pos.com/i/Printer_loading-paper.png)
- __Scannerscale__
  - `>0<` Tare or Zero button
  - Volume - Depress button to cycle through volume levels
    - Press-and-hold to cycle through tone frequencies.


### Troubleshooting Issues
- __Printer__
  - Is it out of paper?  Replace it!
  - Is the paper roll seated properly?  Re-seat it!
  - Are there any red or flashing lights on the front of the printer?
    - Is the "slip light" on?  If so, feed the check endorser any old piece of paper for it to endorse to clear the error.
  - Turn the printer off.  Then on.  Try again.
  - Printer indicators and parts
  ![](http://docs.core-pos.com/i/Printer_Indicators.png)
- __Cash Drawer__
  - Not opening?  See the Printer troubleshooting steps above.
  - Still not opening?  Make sure that the key was removed while in an up/down position.  Otherwise the drawer may be locked, or the electronic drawer kicking mechanism might be turned off.
- __Scannerscale__ Has the weight readout in the scale box frozen?  The scale is non-responsive?
  - There are some errors that will display in the scale box
    - `_ _ _ _` means the scale is in the process of settling itself, just wait.
    - `err -0` means that the scale is registering a weight below 0.00 lbs.
    - `? ? . ? ?` means the POS is receiving messages from the scannerscale that it doesn't understand.
  - Logging out of the POS and then logging back in has proven to resolve some scannerscale issues.
  - Re-tare the scannerscale.  Use the `>0<` button on the front of the scannerscale unit itself.  Make sure the scale platter is empty when performing this step.
  - Use the `WAKEUP` command to reset the scannerscale via the POS.
  - Powercycle the scannerscale - Power off the unit, either by unplugging or flipping the power switch on your register counter.  Wait a few seconds.  Power the unit back on.  Wait until you hear a single loud "beep".  Test the scale and scanning capabilities.
  - If none of these are successful contact your POS technical support provider immediately.  
- __PIN Pads__ - PIN Pads have 2 options for resetting in the event of a freeze or other inoperable behavior.
  - __Reset Terminal (Quick)__ will cause the terminal to reset itself.  This is the same reset that occurs after a transaction closes out.
  - __Reboot Terminal (Slow)__ will cause the terminal to completely reboot.  This will result in a hardware beep, and a delay, before the terminal returns to the ready state and again displays "Swipe Now" on screen.
![](http://docs.core-pos.com/i/Lane_Card-Menu.png)