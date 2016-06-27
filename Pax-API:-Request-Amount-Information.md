A structure for sending amount information. [[Field separator|Pax API: Control Characters]] is `<US>`. The following fields should be sent:

* **Transaction Amount** (required) Format `$$$$$$CC`, unless the transaction type is LOYALTY, in which case this is number of points.
* **Tip Amount** Can be left empty
* **Cash Back Amount** If left empty "and the switch on terminal turn on", the terminal will prompt the user to enter it.
* **Merchant Fee** The merchant surcharge fee for debit or EBT transactions. Should be left empty for other transaction types or if a merchant fee is not used.
* **Tax Amount** The tax amount. Can be left empty
* **Fuel Amount** The fuel amount. "Especially for Fleet Trans.". Can be left empty.
* **Account** The account number, if this field is NULL, terminal will prompt menu to enter it.