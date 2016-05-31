Example `Adress` entity
```php
<?php

namespace Newage\Example\Entity;

use Newage\Annotations\Entity\Annotation;

/**
 * @Annotation\Table({"name":"address"})
 */
class Address
{
    /**
     * @Annotation\Id()
     * @Annotation\Column({"type":"integer", "name":"id"})
     */
    protected $identifier;

    /**
     * @Annotation\Column({"type":"varchar", "length": 50, "name":"street"})
     */
    protected $street;

    /**
     * @Annotation\OneToMany({"targetEntity":"\Example\Entity\Phone", "referencedColumnName":"address_id" })
     */
    protected $phone;
}

```