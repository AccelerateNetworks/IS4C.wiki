At times it can be necessary to temporarily or permanently disable a member account. For instance, if a member is very overdue on equity their account might be temporarily disabled. If a member wishes to leave the co-op their account might be disabled permanently.

Disabling an account will:
* Change the status to non-member (note: member type zero must be a non-member type)
* Remove the member's discount, if any
* Remove the member's charge privileges, if any
* Remove the member from mailing lists
* *Optionally* prevent the account from appearing at the lanes
  * If the InactiveMemLookup plugin is enabled on a lane, inactive members will still appear.

Crucially, these changes are reversible. When account is re-enabled it will revert to its previous status, discount, charge privileges, and mailing preference.

### Inactive vs Terminated
When deactivating account there are two modes to choose from: Inactive or Terminated. There is minimal functional difference. Inactive is intended for when an account is temporarily disabled while Terminated is intended for permanently disabled accounts. However this is not strictly enforced. If an account is accidentally terminated it can still be re-enabled without any issue.

### Reasons for Disabling
When disabling an account you must select one or more reasons that the account is being disabled. Up to 30 different reasons may be defined using the Inactive Account Reasons tool found on the Site Map.

### How to Use
First, the Suspension module must be enabled in Office under Membership Information Modules on the Membership tab of the configuration page. With this module enabled, a section titled Active Status will appear when viewing or editing a member account. 
[[images/active-status.png]]

To disable an account,
* Click Change Status
* Choose Inactive or Terminated to the mode.
* Check one or more reason checkboxes.
* Click Save.

[[images/inactive-reason.png]]

When viewing the membership the Active Status section will now indicate whether the account is inactive or terminated and list the reason(s). 
[[images/inactive-status.png]]

To re-enable an account,
* Click Change Status
* Uncheck all reason checkboxes
* Click Save
