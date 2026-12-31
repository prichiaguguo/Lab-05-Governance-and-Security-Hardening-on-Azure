# Lab 05: Governance and Security Hardening on Azure

Author: Prince C. Aguguo

RBAC, Azure Policy, and Cost Management, mapped to the NIST Cybersecurity Framework.

Watch me do the Lab Here - https://www.loom.com/share/5e6e9d37fda74f7983882adb8e175f60


This lab is about the guardrails around a cloud environment instead of the resources inside it. I answered three questions in a single resource group: who is allowed to do what, which configurations are allowed to be deployed, and how I find out when spending drifts. I created a user with view-only access and proved that user could not change anything. I wrote a policy that blocks VM sizes I haven't approved and tested it in both directions. Then I set up a budget with alerts, and tore it all down afterwards.

## What this builds

Everything is scoped to one resource group, so nothing here touches the rest of my subscription.

| Piece | Name | What it does |
|---|---|---|
| Resource group | `rg-lab05-gov-prince` (East US) | The scope for every control in this lab, and the unit I delete at the end |
| User (Microsoft Entra ID) | `junior-dev-prince`, display name `Junior Developer` | A simulated new hire who starts with no access |
| Role assignment | Reader, scoped to the resource group | Lets that user look but not create, change, or delete |
| Policy assignment | `Restrict-VM-Sizes` (built-in "Allowed virtual machine size SKUs") | Blocks any VM size that is not on the approved list |
| Budget | `Monthly-Lab-Budget`, $50, resets monthly | Emails me at 80% of actual spend and when forecast spend reaches 100% |

The resource group itself stays empty for the whole lab, and that is by design. The role assignment, the policy, and the budget are settings applied to the group, not resources deployed inside it, so they do not appear in its resource list. I never deployed a VM or a storage account: both tests stop at validation.

## Architecture

The numbers on the arrows match the step numbers below.

```mermaid
flowchart LR
    Admin["Me, as Owner"]

    subgraph Entra["Microsoft Entra ID"]
        User["Junior Developer<br/>starts with zero access"]
    end

    subgraph RG["rg-lab05-gov-prince (East US)"]
        Policy["Policy: Restrict-VM-Sizes<br/>approved sizes only"]
        Budget["Budget: Monthly-Lab-Budget<br/>50 USD per month"]
    end

    Admin -->|"2. create user"| User
    Admin -->|"3. assign Reader on the group"| RG
    User -->|"4. try to create a storage account"| RG
    RG -. "AuthorizationFailed" .-> User
    Admin -->|"5. assign policy"| Policy
    Admin -->|"6. validate a VM size"| Policy
    Budget -->|"7. email alerts at 80 percent actual and 100 percent forecast"| Admin
```

## How it maps to the NIST Cybersecurity Framework

| NIST function | Where it shows up in this lab |
|---|---|
| Identify | Creating the user in Entra ID, so I know exactly who the identity is before giving it anything |
| Protect | The Reader role (RBAC) and the VM size policy (Azure Policy) both limit what damage a person or a mistake can do |
| Detect | The budget alerts, because an unexpected cost spike is an early signal of a misconfiguration or a compromised account |
| Respond | What I would do when an alert email arrives (investigate in Cost Analysis). I did not trigger an alert during this lab, so this one is described and not demonstrated |
| Recover | Cleanup: deleting the group and the test user returns the environment to a known good state |

## Steps

### 1. Create the resource group

I created `rg-lab05-gov-prince` in East US. Every control that follows is scoped to this group, which keeps the experiment contained and makes cleanup a single delete.

### 2. Create the user in Microsoft Entra ID

In Entra ID I created a user with the principal name `junior-dev-prince` and the display name `Junior Developer`, and set the password myself instead of auto-generating one.

![Create new user form](docs/images/01-create-user.png)

A new user has no permissions at all. Azure is deny-by-default, and the overview page shows it: zero assigned roles and zero group memberships.

![Junior Developer overview with zero roles and zero groups](docs/images/02-user-zero-roles.png)

### 3. Assign the Reader role on the resource group

On the resource group's **Access control (IAM)** page I added a role assignment: Reader, assigned to Junior Developer. The scope column reads "This resource", which confirms the role applies to this group only. My own Owner role, by contrast, is inherited from the subscription.

![IAM role assignments showing Reader scoped to this resource](docs/images/03-reader-role-assigned.png)

This is least privilege in practice. The user can see what is in the group and nothing else.

### 4. Prove it from the Junior Developer's side

In a separate Incognito window I signed in as Junior Developer. The resource group list shows only `rg-lab05-gov-prince`, with none of my other groups.

![Resource group list showing a single group](docs/images/04-reader-sees-one-group.png)

Then I tried to create a storage account inside that group. Validation failed with `AuthorizationFailed` on `Microsoft.Resources/deployments/validate/action`, over the scope of the resource group. That is the Reader role doing its job. I also tried creating a resource group at the subscription level and got "You do not have permissions to create resource groups", which shows the role gives nothing outside its scope either.

![AuthorizationFailed error when creating a storage account](docs/images/05-authorization-failed.png)

### 5. Assign the VM size policy

In **Policy**, then **Assignments**, I assigned the built-in definition "Allowed virtual machine size SKUs" to the resource group, named it `Restrict-VM-Sizes`, and set the allowed sizes. The effect is Deny, so a non-approved size is rejected at deployment time. This applies to everyone, including me as Owner, which is the difference between Policy and RBAC: RBAC controls who can act, and Policy controls what can be configured.

![Policy assignments list showing Restrict-VM-Sizes scoped to the resource group](docs/images/06-policy-assignment.png)

### 6. Test the policy in both directions

I tested by going through the VM creation form in the portal as far as **Review + create**, and never clicking Create.

A size that is not on the allowed list was blocked with `RequestDisallowedByPolicy`, naming `Restrict-VM-Sizes` as the policy that rejected it.

![Validation failed with RequestDisallowedByPolicy](docs/images/07-policy-blocks-vm.png)

An allowed size, `Standard_D2as_v7`, went through with no policy error and the Create button became available. I stopped there.

![Review page for an allowed VM size with no policy error](docs/images/08-policy-allows-vm.png)

Testing both directions matters. It proves the policy catches violations and also lets approved configurations through. Getting here took a few corrections, which I wrote up under Troubleshooting below.

### 7. Set up the budget

On the resource group I created `Monthly-Lab-Budget` for $50 with a billing-month reset and a one-year expiry. I added two alerts: an Actual alert at 80% ($40) and a Forecasted alert at 100% ($50), both emailing me.

![Budget with both alert conditions](docs/images/09-budget-alerts.png)

A budget does not stop spending, delete anything, or block new resources. It is a smoke detector, and I am still the one who has to respond. The Forecasted alert is the more useful of the two, because it fires when the current trend will overshoot the limit, before the money is spent.

### 8. Clean up

I opened the resource group and chose **Delete resource group**. Azure makes you type the group's name to confirm, which is a deliberate speed bump against deleting the wrong thing. The resource list behind the panel reads "Showing 0 of 0", which is what I expected: nothing was ever deployed in the group, because the role, the policy, and the budget are settings on the group and not resources inside it.

![Delete confirmation for rg-lab05-gov-prince with an empty resource list](docs/images/10a-delete-resource-group.png)

Deleting the group removed the policy assignment, the budget, and the role assignment scoped to it. The Entra user is not inside the resource group, so I deleted `junior-dev-prince` separately. Then I checked that both were gone.

![Resource group and test user no longer listed](docs/images/10b-cleanup-verified.png)

## Troubleshooting

These are the real problems I hit, in the order they happened.

**I accidentally deployed a real VM before starting properly.** The instructor video tests the policy by creating a VM, and I followed along and clicked through **Create**, so a VM, public IP, disk, NSG, network interface, and VNet got deployed into a resource group named `rg-lab05-policy-prince`. The written lab only has you go as far as the review screen. I noticed because the group's resource list showed a running VM. I deleted that whole resource group, created the clean `rg-lab05-gov-prince`, and redid the policy test properly. Deleting the group removes everything inside it in one step, so nothing was left behind to bill.

**Sign-in failed with AADSTS50011 (redirect URI mismatch).** When I tried to sign in as Junior Developer, the URL I had typed contained a trailing dot (`portal.azure.com.`), and Microsoft rejected it because it did not match the app's registered redirect address. Retyping `portal.azure.com` without the dot fixed it. It had nothing to do with the role or the user.

**The approved VM sizes were not available in my subscription.** The lab allows `Standard_B1s` and `Standard_B1ms`, but neither was offered for my subscription in East US, so I could not get a passing validation with them. I added a size my subscription did offer, `Standard_D2as_v7`, to the policy's allowed list and kept the two B sizes in it.

**The policy kept blocking the size I thought I had allowed.** After editing the policy I retested and still got `RequestDisallowedByPolicy`. I assumed it was propagation delay. It was not: I had allowed `Standard_D2as_v7` but had been testing `Standard_D2als_v7`, which differs by a single letter. Azure Policy matches the exact size name, so the near-identical size was correctly rejected. Selecting the exact size I had allowed fixed it, and the near-miss ended up being a good demonstration of how strict the match is. The two review screenshots in step 6 show the pair: `D2als_v7` blocked, then `D2as_v7` allowed.

**No green "Validation passed" banner.** On the allowed size the banner did not show on the review page. What did show was no error, the allowed size in the Price section, and an active Create button, where the blocked attempt had a red banner and a greyed-out button.

## What I would do differently

- **Never click Create when the test is validation.** A form being fillable all the way to the end does not mean the test needs it. If the point is to see whether Azure accepts or rejects something, the review screen is enough.
- **Check which sizes my subscription can actually use before writing the policy.** I would look in the size picker first, or list available sizes with the CLI, and build the allowed list from sizes that are really available. That would have saved the detour with the two B sizes.
- **Copy exact names instead of retyping.** The one-letter difference between `D2als_v7` and `D2as_v7` cost me time. For anything that is matched exactly, I now copy the string from the list.
- **Delete mistakes immediately and by group.** When something deploys by accident, the fastest and cleanest fix is deleting its resource group, which removes every dependent resource, so nothing gets orphaned.
- **Redact as I capture.** I took full-window screenshots that contained my tenant domain and subscription ID, then boxed them out afterwards, and a couple needed a second pass. Cropping to the relevant part and covering identifiers in the first pass is faster and safer.
- **Pair the budget with an action group.** An email depends on me noticing it. In a real environment I would attach an action group that notifies a channel or triggers an automatic response.

## What I'd do next

- Rebuild this lab as code (Terraform or Bicep) so the user, role assignment, policy assignment, and budget can be created and destroyed in one repeatable run, following the approach from my Terraform lab.
- Use a custom role instead of a built-in one, scoped to exactly the permissions needed.
- Assign the policy at a management group or subscription level and compare it to the single-group scope used here.
- Review the inherited privileged role assignments on my subscription. The IAM page shows two managed identities from Azure Resource Mover with Contributor and User Access Administrator roles at the subscription level, left over from an earlier lab.

## Cost

Nothing in this lab is meant to cost anything. Entra users, role assignments, policy, and budgets are free. The only real spend risk was the accidental VM, which I deleted along with its resource group the same afternoon.

## Repository layout

```
.
├── README.md
└── docs/
    └── images/
        ├── 01-create-user.png
        ├── 02-user-zero-roles.png
        ├── 03-reader-role-assigned.png
        ├── 04-reader-sees-one-group.png
        ├── 05-authorization-failed.png
        ├── 06-policy-assignment.png
        ├── 07-policy-blocks-vm.png
        ├── 08-policy-allows-vm.png
        ├── 09-budget-alerts.png
        ├── 10a-delete-resource-group.png
        └── 10b-cleanup-verified.png
```

This lab was done entirely in the Azure portal, so there is no code to commit. Subscription IDs, tenant names, and email addresses are covered in the screenshots.
