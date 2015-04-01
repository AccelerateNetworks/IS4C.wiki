The UPC parser provides three extra API classes for modularity in: handling special store-specific UPCs so they don't have to be hard-coded, allowing discounts to be calculated differently by location, and allowing pricing methods to vary by location.

### Special UPCs
This collection of classes handles UPCs that aren't actually products. For example, at WFC I use UPC prefix "4" on barcoded member cards and custom coupons; someone else may use the prefix differently or just not need that code enabled. _Note: Special UPCs cannot exist in the products table or they will be treated like normal items_.

All Special UPC object should subclass SpecialUPC (lib/Scanning/SpecialUPC.php) and implement two methods:
* is_special(string upc) - return true is the module handles this upc, false otherwise
* handle(string upc, array json) - perform whatever operations the upc should trigger. handle() should return a json array with the same formatting as a parser object [Reference](https://github.com/CORE-POS/IS4C/wiki/Input-Parsing-and-Control-Flow). The json argument passed in will have all the required fields; handle() just needs to make updates.

### Special UPC example
UPC 8005 switches to a member list at some store (or used to at some point and was still hardcoded in)
```php
class WackyPLU extends SpecialUPC 
{
    function is_special($upc)
    {
        if ($upc == "0000000008005") {
            return true;
        }

        return false;
    }
	
    function handle($upc,$json)
    {
        $json['main_frame'] = MiscLib::baseURL().'gui-modules/memlist.php';
    
        return $json;
    }
}
```

### Discount Types
Calculating discounts and pricing is done based on opdata.products.discounttype. This column is an integer, and simply hard-coding checks for a specific value is bound to eventually conflict with another location's usage. Values zero through 63 are reserved for use with DiscountType modules provided in the default install. Values 64 through 127 may be customized on a per-coop basis to correspond to any available DiscountType.

All Discount Type objects should subclass DiscountType (lib/Scanning/DiscountType.php) and implement the following method:
* priceInfo(array $row, integer $quantity) - given the $row from opdata.products, this method should return a keyed array with four entries: regPrice, unitPrice, discount, and memDiscount. These entries correspond with columns of the same name in translog.localtemptrans.

There are four additional, optional methods that may be define as needed:
* addDiscountLine() - if you want to add an informational "YOU SAVED" line to the transaction, do so here.
* isSale() - returns true if this is the discount type for "normal" pricing. Parent version return false.
* isMemberOnly() - returns true if the sale is only applicable to members. Parent version return false.
* isStaffOnly() - returns true is the sale is only applicable to staff. Parent version return false.

### Discount Type Example
Here's a simple sale (see actual implementation for optional methods):
```php
class EveryoneSale extends DiscountType 
{
    function priceInfo($row, $quantity)
    {
        $ret = array(
            'regPrice'  => $row['normal_price'],
            'unitPrice' => $row['special_price'],
            'memDiscount'  => 0
        );

        $ret['discount'] = ($ret['regPrice'] - $ret['unitPrice']) * $quantity;

        return $ret;
    }
}
```

### Price Methods
Price Methods also deal with calculating prices and discounts, but based on opdata.products.pricemethod (or opdata.products.specialpricemethod for sales). There's a bit of overlap with Discount Types in that respect. The key difference is that price method objects are responsible for adding the item to the transaction. In general, additional price methods beyond the basic case have to do with grouped sales and keep track of which items in a transaction are part of the group. Values zero through 99 are reserved for built in price methods; values 100 and above can be used for custom price methods.

All Price Method objects should subclass PriceMethod (lib/Scanning/PriceMethod.php) and implement the following method:
* addItem(array $row, double $quantity, object $priceObj) - given the row from opdata.products, quantity, and discount type object (see above), this method should add the item to the transaction. The return value of this method is currently ignored.