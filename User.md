An example `entity` for `User`

``` php
<?php

namespace Newage\Example\Entity;

use Newage\Annotations\Entity\Annotation;

/**
* @Annotation\Table({"name":"users"})
*/
class User
{
    /**
     * @Annotation\Id()
     * @Annotation\Column({"type":"integer", "name":"id"})
     */
    protected $identifier;
    
    /**
     * @Annotation\Column({"type":"varchar", "length": 200, "unique": true, "name":"name"})
     */
    protected $name;
    
    /**
     * @Annotation\Column({"type":"varchar", "length": 50, "name":"login"})
     */
    protected $login;
    
    /**
     * @Annotation\Column({"type":"integer", "name":"role_id"})
     * @Annotation\OneToOne({"targetEntity":"\Example\Entity\Role",
     *     "columnName":"role_id",
     *     "referencedColumnName":"id"
     * })
     */
    protected $role;
    
    /**
     * @Annotation\Column({"type":"varchar", "length": 50, "name": "password"})
     */
    protected $password;

    /**
     * @Annotation\ManyToMany({"targetEntity":"\Example\Entity\Address",
     *     "table":"user_address_rel",
     *     "joinColumns":{"columnName":"id", "referencedColumnName":"user_id"},
     *     "joinTargetColumns":{"columnName":"address_id", "referencedColumnName":"id"}
     * })
     */
    protected $address;
}
```