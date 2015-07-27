Welcome to the Kendo wiki!

## Definitions

- **Rule**: defines the properties of a rule. for example, resource, role, user-identifier, control status...etc.

- **Action**: the action of a rule, valid value can be deny or allow.

- **Rule Set**: defines one or more **Rule** for specific users or roles, the rule objects can be role-based rule class or user-based rule class. It does not contain the access control status.

- **Resource**: the resource used in the system, which can be "controller action", "model", "collection", "route" or anything.

- **Operation**: an operation that can be happened on a resource, which can be "create", "update", "delete" or any customized identifier (string).

## Components

- **RoleBasedRule**: role-based **Rule**. (may contain the access control status for specific rule).

- **UserBasedRule**: user-based **Rule**. (may contain the access control status for specific user).

- **RuleSet**: contains one or more **Rule** for specific users or roles, the rule objects can be role-based rule class or user-based rule class.

- **AccessControl**: manages the configuration of RuleSet objects. An *AccessControl** class may contains one or more RuleSet objects.

- **DatabaseAccessControl**: manages the configuration of RuleSet objects from database.

- **Authorizer**: given an user object, validate the permission by its role or user identifier.

## API

### Authorizer

### DatabaseAccessControl

### AccessControl

### Rule

### RuleSet
