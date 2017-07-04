
Nette extension
---------------

you register extension to your neon config
```neon
extensions: 
    eet: Galek\ApiEET\DI\ApiEETExtension
```

and settings
```neon
eet:    
    auth: 'TEaOzAz3iZaFHyg7QwKolAVViYEJhphe'
    dic_popl: 'CZ1212121218'
    id_provoz: 666
    id_pokl: "ZKP-1"
    productsWithDph: true
    dph: 21
    footerReceipt: null
    downloadReceipt: true
    downloadPath: %appDir%/../download/eet/
```

Presenter
```php
<?php
namespace App\Presenters;  
    
class HomepagePresenter extends BasePresenter
{
    /**
     * @var \App\Galek\Service\EET\Sender @inject
     */
    public $eet;
    
 }
```

