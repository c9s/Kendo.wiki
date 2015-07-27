Welcome to the Kendo wiki!

## Definition

- **Rule**: defines the properties of a rule. for example, resource, role, user-identifier, control status...etc.
- **Rule Set**: defines one or more access rules for specific users or roles, the rule objects can be role-based rule class or user-based rule class. It does not contain the access control status.
- **Action**: the action of a rule, can be deny or allow.
- **Resource**: the resource used in the system, which can be "controller action", "model", "collection", "route" or anything.

## Components

- **RuleSet**: contains one or more access rules for specific users or roles, the rule objects can be role-based rule class or user-based rule class. It does not contain the access control status.

- **AccessControl**: manages the configuration of RuleSet objects. An *AccessControl** class may contains one or more RuleSet objects.

- **DatabaseAccessControl**: manages the configuration of RuleSet objects from database.

- **RoleBasedRule**: role-based rule class. (may contain the access control status for specific rule).

- **UserBasedRule**: user-based rule class. (may contain the access control status for specific user).

- **Authorizer**: given an user object, validate the permission by its role or user identifier.


## API

### Authorizer

### DatabaseAccessControl

### AccessControl

### Rule

### RuleSet
