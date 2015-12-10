*We've identified this as one of the "clunkier" areas of CORE-POS, so it's a little cumbersome to perform now.  But hopefully we can improve in future software updates.*

That said, here are the steps:

1. Go to the Admin menu in Fannie.  You'll find an option at the bottom of the pop-up menu called Receipt Messages.  Click it.
  - *NOTE: If you don't see this option contact your POS support provider and request this.*
2. Select the "Type of Text" from the pull-down menu.  *fig. 1*  You will be presented with the current custom messages for the selected type. *fig. 2*  You may edit freely, delete, or add new lines.  Don't forget to click "Save".
  - *NOTE: The character limit for receipt messages is 55 characters.  This includes spaces and punctuation.
4. Next you need to sync the messages to the lanes.  Referring to *fig. 3* below:
  1. Go to Synchronize
  2. Other Data
  3. Enter "customReceipt" into the Other Table field
  4. Click Send Data.
4. That ought to do it.  

One note:  If a cashier is logged in during the Synchronization step, the new receipt messages *may* not appear on receipts until that cashier first logs out, then logs back in.

*fig. 1*

![](http://docs.core-pos.com/i/Fannie-LaneTextStrings-Select.png)

*fig. 2*

![](http://docs.core-pos.com/i/Fannie-LaneTextStrings-Edit.png)

*fig. 3*

![](http://docs.core-pos.com/i/Fannie___Sync_Lane-rcpt-msg.png)