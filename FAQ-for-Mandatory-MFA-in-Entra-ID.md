There's been a lot of confusion around [this announcement](https://azure.microsoft.com/en-us/blog/announcing-mandatory-multi-factor-authentication-for-azure-sign-in/), so I'll use this FAQ to hopefully assuage some fears based on calls I've had with customers and conversations with the Product Group.

**What is happening?**
> * Multifactor authentication (MFA) will be a requirement for the Azure Portal, the Entra Portal, and the Intune Portal starting in October of 2024. 
> * Multifactor authentication will be required for Azure CLI, Azure PowerShell, Azure mobile app, and Infrastructure as Code (IoC) tools starting in early 2025.

**Will my users be required to use MFA to get into Office or Windows?**
> No. However, you really, really, **REALLY** need to get them to register for MFA.

**Will this break things in my environment?**
> It depends. If you have "service accounts" (i.e. a username@domain.com name that could, technically, be used to log into something) running code or some other automation, then that code or automation will 100% stop working.

**Oh man, stuff is definitely going to break. :( What do I do?**
> Find out who isn't using MFA using the [Export-MsIdZaureMfaReport](https://azuread.github.io/MSIdentityTools/commands/Export-MsIdAzureMfaReport/) PowerShell cmdlet. This exports any users that have signed into the Azure Portal, Azure CLI, or Azure PowerShell in the past 30 days. You can also use the [Multifactor Authentication Gaps workbook](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/workbook-mfa-gaps) to get more useful information.

**Are we done? Is it over?**
> No. You'll need to create Conditional Access policies in Report-Only mode to see who is using these resources and to determine if they would have been blocked from getting in due to no MFA. You'll also need to migrate the work done by those service accounts over to [Service Principals](https://learn.microsoft.com/en-us/entra/architecture/secure-service-accounts) or some other kind of [Workload Identity](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-overview).

**What about break-glass accounts? If I exclude them from Conditional Access, they won't be affected, right?**
> **WRONG.** You need to register a security key with these accounts. If you don't, you cannot get into the Azure, Entra, or Intune portal.

**How will this work? Is there a Microsoft-managed Conditional Access policy that will magically appear?**
> The apps themselves (i.e. the Portals, CLI, etc.) will be looking for an MFA claim in the token itself. If that is missing, the user will be forced to register for MFA.

**Will I need to use MFA every time I use a portal?**
> It depends on the session rules you have specified now. If you haven't changed the default lifetime of a token, that is what will be honored. For more details, see this link: [MFA Session Lifetime](https://learn.microsoft.com/en-us/entra/identity/authentication/concepts-azure-multi-factor-authentication-prompts-session-lifetime).

**What if I don't use Azure MFA? Will I have to now?**
> No. As long as your MFA provider is integrated directly with your federated IdP **AND** the federated IdP must be configured to send an MFA claim.

**We'll never be done in time. :( Can I request an extension?**
> Yes, go to [this link](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication#request-more-time-to-prepare-for-enforcement) for more details. You must be a Global Administrator to make the request.

Source: [Planning for mandatory multifactor authentication for Azure and other administration portals](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication#request-more-time-to-prepare-for-enforcement)