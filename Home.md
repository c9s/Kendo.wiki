Welcome to the Kendo wiki!

## Definitions

- **Rule**: defines the properties of a rule. for example, resource, role, user-identifier, control status...etc.

- **Action**: the action of a rule, valid value can be deny or allow.

- **Resource**: the resource used in the system, which can be "controller action", "model", "collection", "route" or anything.

- **Rule Set**: defines one or more **Rule** for user or role. It also contains the resource information used in the rules.

- **Operation**: an operation that can be happened on a resource, which can be "create", "update", "delete" or any customized identifier (string).

## Components

- **RoleBasedRule**: role-based **Rule**. (may contain the access control status for specific rule).

- **UserBasedRule**: user-based **Rule**. (may contain the access control status for specific user).

- **RuleSet**: contains one or more **Rule** for specific users or roles, the rule objects can be role-based rule class or user-based rule class.

- **ControlAdapter**: manages the configuration of RuleSet objects. It may contains one or more RuleSet objects.

- **PDOControlAdapter**: manages the configuration of RuleSet objects from database.

- **Authorizer**: given an user object, validate the permission by its role or user identifier.

- **UserAuthorizer**

- **RoleAuthorizer**

## API

### Authorizer

```php
$userAuthorizer = new UserAuthorizer($ruleLoader);
$userAuthorizer->authorize($user, 'product', 'create');

$roleAuthorizer = new RoleAuthorizer($ruleLoader);
$roleAuthorizer->authorize($user, 'product' ,'create');

$authorizer = new ChainedAuthorizer($userAuthorizer, $roleAuthorizer);
$authorizer->authorize($user, 'product', 'create');
```

### PDOControlAdapter

### ControlAdapter

### Rule

### RuleSet
