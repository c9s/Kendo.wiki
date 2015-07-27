Welcome to the Kendo wiki!

## Definition

- **RuleSet**: defines one or more access rules for specific users or roles, the rule objects can be role-based rule class or user-based rule class. It does not contain the access control status. 
- **AccessControl**: manages the configuration of RuleSet classes.
- **DatabaseAccessControl**: manages the configuration of RuleSet classes from database.
- **RoleBasedRule**: role-based rule class. (may contain the access control status for specific rule).
- **UserBasedRule**: user-based rule class. (may contain the access control status for specific user).
- **Authorizer**: given an user object, validate the permission by its role or user identifier.

## API

### Authorizer

### DatabaseAccessControl

### AccessControl

### Rule

### RuleSet
