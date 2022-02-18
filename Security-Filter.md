# Filtrage par user
ajouter annotation sur l'entité  
```
...
 * @SecurityFilter(user_id_filter={"id"})
...
class User implements UserInterface, PasswordAuthenticatedUserInterface
{
    /**
     * @ORM\Id
     * @ORM\GeneratedValue
     * @ORM\Column(type="integer")
     */
    private $id;
...

```
ou  
```
...
 * @SecurityFilter(user_id_filter={"user"})`  
...
class UserParty
{
    /**
     * @ORM\ManyToOne(targetEntity=User::class, inversedBy="userParties")
     * @ORM\JoinColumn(nullable=false)
     */
    private $user;
...
```  
**user_id_filter**: liste des attributs de l'entité correspondants à un user
# Filtrage par party
ajouter annotation sur l'entité  
```
 * @SecurityFilter(party_id_filter={"id":{"filters":{SecurityFilter::PARTY, SecurityFilter::PARTNER}}})
...
class Party
{
    /**
     * @ORM\Id
     * @ORM\GeneratedValue
     * @ORM\Column(type="integer")
     */
    private $id;
...
```
**party_id_filter** : tableau des attributs party  
**"id"** nom de l'attribut à filtrer  
**"filters"** : tableau des options de filtrage  
ou
```
 * @SecurityFilter(party_id_filter={"account":{"targetEntity":BankAccount::class}})
...
class BankOperation
{
...
    /**
     * @ORM\ManyToOne(targetEntity=BankAccount::class, inversedBy="operations")
     * @ORM\JoinColumn(nullable=false)
     */
    #[ApiProperty(fetchEager: true)]
    private $account;
...
```
avec **"account"** : l'attribut d'association sur lequel remonter  
**"targetEntity"** sa classe d'entité  
**attention**: methode récursive
# code
## classe d'annotation
```
<?php

namespace App\Annotations;

/**
 * @Annotation
 * @Target({"CLASS"})
 * Filters to apply
 * set the attribut name, not the table field name
 */
class SecurityFilter
{
    const PARTY = 1;
    const PARTNER = 0;

    /** @var array */
    public $party_id_filter = [];
    /** @var array */
    public $user_id_filter = [];
}
```
## classe de filtrage  
appelée par api plateforme en auto  
```
<?php

// src/EventSubscriber/UserSubscriber.php
namespace App\Doctrine;

use ApiPlatform\Core\Bridge\Doctrine\Orm\Extension\QueryCollectionExtensionInterface;
use ApiPlatform\Core\Bridge\Doctrine\Orm\Extension\QueryItemExtensionInterface;
use Doctrine\ORM\QueryBuilder;
use ApiPlatform\Core\Bridge\Doctrine\Orm\Util\QueryNameGeneratorInterface;
use App\Annotations\SecurityFilter;
use App\Entity\User;
use App\Repository\UserPartyRepository;
use App\Type\CategoryUserPartyType;
use Doctrine\Common\Annotations\Reader;
use ReflectionClass;
use Symfony\Component\Security\Core\Security;

class CurrentPartyExtension implements QueryCollectionExtensionInterface, QueryItemExtensionInterface
{
    private array $partyIds;
    private array $partnerIds;

    /** @var User */
    private $current_user;
    public function __construct(
        private Reader $reader,
        private Security $security,
        private UserPartyRepository $userParty_r
    ) {
        $this->current_user = $this->security->getUser();
        //get user ids :TODO cache
        $this->partyIds = $this->userParty_r->getPartyIds($this->current_user, CategoryUserPartyType::CATEGORY_OWNER); //get list of ids allowed for this user
        $this->partnerIds = $this->userParty_r->getPartyIds($this->current_user, CategoryUserPartyType::CATEGORY_PARTNER); //get list of ids allowed for this user

    }

    public function applyToItem(
        QueryBuilder $queryBuilder,
        QueryNameGeneratorInterface $queryNameGenerator,
        string $resourceClass,
        array $identifiers,
        ?string $operationName = null,
        array $context = []
    ) {
        $this->addWhere($queryBuilder, $resourceClass);
    }

    public function applyToCollection(
        QueryBuilder $queryBuilder,
        QueryNameGeneratorInterface $queryNameGenerator,
        string $resourceClass,
        ?string $operationName = null
    ) {
        $this->addWhere($queryBuilder, $resourceClass);
    }

    private function addWhere(
        QueryBuilder $queryBuilder,
        string $resourceClass
    ) {
        $targetTableAlias  = $queryBuilder->getRootAliases()[0];
        $this->addFilter(
            $queryBuilder,
            $targetTableAlias,
            $resourceClass
        );
    }

    private function addFilter(
        QueryBuilder $queryBuilder,
        string $alias,
        string $resourceClass
    ) {

        //is Entity relevant to SecurityFilter Annotation
        /** @var SecurityFilter */
        $securityFilter = $this->reader->getClassAnnotation(new ReflectionClass($resourceClass), SecurityFilter::class);

        if (!is_null($securityFilter) && !empty($securityFilter->party_id_filter)) {
            //apply filter on party id

            foreach ($securityFilter->party_id_filter as $field => $attr) {
                //field can be an attribut of the current entity, 
                //or an association to an other entity

                if (isset($attr["filters"])) {
                    //not association: direct use field as party id
                    $this->addPartyField($field, $attr["filters"], $queryBuilder, $alias);
                } elseif (isset($attr["targetEntity"])) {
                    //field is an association 
                    //add it to the query
                    $queryBuilder->innerJoin("$alias.$field", "secu_$field");
                    //dd($queryBuilder);
                    //filter using this entity
                    $this->addFilter($queryBuilder, "secu_$field", $attr["targetEntity"]);
                }
            }
        }
    }

    private function addPartyField(
        $field,
        array $filters,
        QueryBuilder $queryBuilder,
        string $alias
    ) {
        $ids = [0]; //by defaukt no party access
        foreach ($filters as $filter) {
            switch ($filter) {
                case SecurityFilter::PARTY:
                    $ids = array_merge($ids, $this->partyIds);
                    break;

                case SecurityFilter::PARTNER:
                    $ids = array_merge($ids, $this->partnerIds);
                    break;

                default:
                    break;
            }
        }
        $ids = array_unique($ids);
        $queryBuilder->andWhere($queryBuilder->expr()->in("$alias.$field", $ids)); // filter party id

    }
}

```