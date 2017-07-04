Authentication token
```php
$auth = "XXXXXXXX";
```

DIČ / VAT number
```php
$dic_popl = "CZ0000019";
```

Identification of workshop
```php
$id_provoz = "1";
```

Identification number of treasury
```php
$id_pokl = "1";
```

Will you add products to receipt with tax ? 
```php
$productsWithDPH = false;
```

Tax number in percent (21%)
```php
$dph = 21;
```

Can you download receipt to your server ?   
**You must have disabled download with authentication (important)!**
```php
$downloadReceipt = false;
```

if you enable download receipt, you must set path to download.  
**Directory must have permissions (important)!**
```php
$downloadPath = null;
```

Footer text, which will be in footer of receipt
```php
$footerReceipt = "Something";
```