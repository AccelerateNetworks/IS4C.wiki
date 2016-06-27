*Mostly from page 54 of the docs*

* **Administration Commands**
 * **Initialize** (`A00`, `A01`): PAX terminal initialization process, this command must be call before transaction can be processed.
 * **Get variable** (`A02`, `A03`): Get the value of the control parameter variable
 * **Set variable** (`A04`, `A05`): Set the value of the control parameter variable
 * **Show dialog** (`A06`, `A07`): Show a screen with optional message lines, buttons, signature box
 * **Get signature** (`A08`, `A09`): Get the signature image (MT30 only)
 * **Show message** (`A10`, `A11`): Show message on terminal
 * **Clear message** (`A12`, `A13`): Clear the message buffer on terminal
 * **Cancel** (`A14`, `A15`): Terminate previous command.
 * **Reset** (`A16`, `A17`): This command is used to set the terminal to the idle state and reset terminal’s internal logic and ready for the next transaction.
 * **Update Resource File** (`A18`, `A19`): This command is used to update the resource file like idle image, EMV parameters.
 * **[[Do Signature|Pax API: Do Signature]]** (`A20`, `A21`): This command is used to do signature. (Depends on hardware configuration).
 * **Delete Image** (`A22`, `A23`): This command is used to delete the image. (Depends on hardware configuration).
 * **Show message center-aligned** (`A24`, `A25`): Show message center-aligned.
 * **Reboot** (`A26`, `A27`): To reboot.
 * **Get PIN Block** (`A28`, `A29`): PIN entry on terminal.
 * **Input Account** (`A30`, `A31`): Get card input on terminal.
 * **Reset MSR** (`A32`, `A33`): Reset MSR buffer.
 * **Report Status** (N/A, `A35`): Report status back.
 * **Input Text** (`A36`, `A37`): Get text input.
 * **Check File** (`A38`, `A39`): Check file existence.
 * **Authorize Card** (`A40`, `A41`): Authorize contact EMV card.
 * **Complete Online EMV** (`A42`, `A43`): Complete the online authorized EMV transaction.
 * **Remove Card** (`A44`, `A45`): Prompt the cardholder to remove the card.
 * **Get EMV TLV Data** (`A46`, `A47`): Get EMV TLV Data from terminal.
 * **Set EMV TVL Data** (`A48`, `A49`): Set EMV TLV Data from terminal.
 * **Input Account with EMV** (`A50`, `A51`): Get account input with EMV card support.
 * **Complete Contactless EMV** (`A52`, `A53`): Complete the contactless EMV transaction.
 * **Set SAF Parameters** (`A54`, `A55`): Set parameters for Store & Forward(SAF).
 * **Show TextBox** (`A56`, `A57`): Show TextBox on terminal.
* **[[Transaction Commands|Pax API: Transaction Commands]]**
 * **Do Credit** (`T00`, `T01`): Do credit payment transaction.
 * **Do Debit** (`T02`, `T03`): Do debit payment transaction.
 * **Do EBT** (`T04`, `T05`): Do EBT payment transaction
 * **Do Gift** (`T06`, `T07`): Do gift payment transaction.
 * **Do Loyalty** (`T08`, `T09`): Do loyalty payment transaction.
 * **Do Cash** (`T10`, `T11`): Do cash payment transaction.
 * **Do Check** (`T12`, `T13`): Do check payment transaction.
* **Batch commands**
 * **Batch Close** (`B00`, `B01`): Do the batch close.
 * **Force Batch Close** (`B02`, `B03`): Do force batch close.
 * **Batch Clear** (`B04`, `B05`): Delete local batch.
 * **SAF Upload** (`B06`, `B07`): Upload SAF trans.
 * **Delete SAF File** (`B08`, `B09`): Delete SAF file.
* **Report Commands**
 * **Local Total Report** (`R00`, `R01`): Report terminal local total.
 * **Local Detail Report** (`R02`, `R03`): Report terminal local detail.
 * **Local Failed Report** (`R04`, `R05`): Report failed transaction when upload failed.
 * **Host Report** (`R06`, `R07`): Rport the batch info of the host.
 * **History Report** (`R08`, `R09`): Report the last batch info.
 * **SAF Summary Report** (`R10`, `R11`): Report SAF summary.