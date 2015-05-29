### Sign In / Sign Out / Lock
![](http://docs.core-pos.com/i/Lane_Signin.png)
- All register functions require that a unique cashier password be entered first.  All entries made on a lane are tied to the employee number associated with this login.
- There are 2 levels of permissions for all register functions.
  - __Cashier__ logins are allowed to do basic cashiering functions such as ring in items and accept tenders
  - __Manager__ logins are required for any operation that is designated as admin-only.  These functions are configurable via the Lane Installer Interface and may include cancels, suspend/resumes, printing of tender reports, issuing refunds, applying line-item discounts, or voiding above a specified dollar amount.
- __Training Mode__ may be used for training/testing purposes.  The POS _will_ record activity under training mode _however_ all transactions rung under training mode will be ignored by ALL reports, and tender reports.  Additionally, Attempts made to authorize payment cards while signed into training mode will result in an error.
  - To access training mode sign in using the password __9999__
  - Please Note: The CASHIER will display "Training Mode" and the top of the screen will display a red bar indicating that the lane is logged in to training mode.  This is a visual alert to cashiers to prevent accidentally ringing out actual customers while logged into training mode.
![](http://docs.core-pos.com/i/Lane_training-mode.png)
- Any time a cashier steps away from a register for any reason they should be using the `LOCK` function to lock their screen.  This is a basic security precaution and should be a part of any cashier training program.
![](http://docs.core-pos.com/i/Lane_Lock.png)
  - To unlock the screen upon returning to the register, simply re-enter your cashier password.
  - Cashiers with Manager-level permissions have the ability to unlock ANY cashiers screen.  Non-manager cashiers do not have this capability.
- Signing out, while practice varies from store to store, the intention is that cashiers sign out of their lane only once, at the end of their shift (or possibly on their lunch break as well).  To sign out use the `SIGN OUT` function.  Often this is performed by holding `SHIFT` + `LOCK`.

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
- __Weighing items__ Place items in the center of the scale platter (the horizontal surface of the scannerscale) and enter the PLU for the item followed by `[ENTER]`.
  - Make sure that the item is completely on the scale platter.
  - Make sure that nothing else is also on the scale platter (like your thumb!)
  - For weighing large items or oddly shaped items:
![](http://docs.core-pos.com/i/scannerscale_large-item-weighing.png)
- __Entering a Tare Weight__
- __Searching for items__
- Voiding items
- Refunding items
- Price Check
- Manually Entering Items
  - `1.23``@``[PLU]``[ENTER]`
  - `52``TARE``[ENTER]` `[PLU]``[ENTER]`
- Price Overrides

### Transaction Operations
- Tendering a transaction
- Canceling a transaction
- Suspending a transaction
- Resuming a transaction

### Troubleshooting Issues
- __Printer__
  - Is it out of paper?  Replace it!
  - Is the paper roll seated properly?  Re-seat it!
  - Are there any red or flashing lights on the front of the printer?
    - Is the "slip light" on?  If so, feed the check endorser any old piece of paper for it to endorse to clear the error.
  - Turn the printer off.  Then on.  Try again.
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