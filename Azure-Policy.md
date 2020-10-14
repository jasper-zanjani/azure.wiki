**Azure Policy** is a service that can create, assign, and manage policies to enforce governance. Policy definitions, authored in JSON, implement policy by describing desired behavior for Azure resources when they are created or updated.

To implement policy, a **policy definition** is created first, then a **policy assignment** assigns it to a scope. Policy definitions can be packaged together using **initiative definitions** and applied to a scope using **initiative assignments**

[RBAC roles](RBAC#roles) **deny by default and allow explicitly**. But Azure Policy **allows by default and denies explicitly**

Policies can be applied at the **management group**, **subscription**, or **resource group** scope, with all child resources and resource groups being affected.

## Schema
Azure Policy definition schema elements:
  - `mode`: which resources are scoped
    - `all`: both resource groups and all resources (default for policies defined in Portal)
    - `indexed`: only resource types that support tags and location (not all of them do)
  - `policyRule`
    - `if` block defines one or more conditions with logical operators
      - `field`: `type` represents type of resource being created based on the resource provider it belongs to
    - `then`: action to be taken
      - `effect` can have several values
        - `deny` generate an event in the activity log and fail the request
        - `audit` generate a warning event in the activity log but do not fail the request
        - `append` adds defined set of fields to the request
        - `auditifnotexists` enables auditing if a resource doesn't exist
        - `deployifnotexists` deploy a resource if it doesn't already exist
        - `disabled` don't evaluate resources for compliance to policy
      - `details`
  - `parameters`: make policy definitions reusable
    - name: i.e. `listOfAllowedSKUs`
      - `type` can be `string` or `array`
      - `metadata` is used by the Portal to display information for parameters; includes sub-properties `displayName`, `description`, and optionally `strongType`. `strongType` will produce a context menu of selections available populated by resources matching the value (i.e. if `vmSKUs` is the value it will produce a list of VMs when applying the policy)
      - `defaultValue`
      - `allowedValues`