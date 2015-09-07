*We've identified this as one of the "clunkier" areas of CORE-POS, so it's a little cumbersome to perform now.  But hopefully we can improve in future software updates.*

That said, here are the steps:

1. Go to the Admin menu in Fannie.  You'll find an option at the bottom of the pop-up menu called Receipt Messages.  Click it.
  - *NOTE: If you don't see this option contact your POS support provider and request this.*
2. You'll see the receipt messages listed out in lines 1-9 as shown in *fig. 1*.  Your number of footer lines may vary.  Edit any of these and save your changes.
  - *NOTE: The character limit for receipt messages is 55 characters.  This includes spaces and punctuation.
3. Next you need to sync the messages to the lanes.  Referring to *fig. 2* below:
  1. Go to Synchronize
  2. Other Data
  3. Enter "customReceipt" into the Other Table field
  4. Click Send Data.
4. That ought to do it.  

One note:  If a cashier is logged in during the Synchronization step, the new receipt messages *may* not appear on receipts until that cashier first logs out, then logs back in.

*fig. 1*

![](http://docs.core-pos.com/i/CORE_PoS_Global_Lane_Configuration__Text_Strings-rcpt-msg.png)

*fig. 2*

![](http://docs.core-pos.com/i/Fannie___Sync_Lane-rcpt-msg.png)