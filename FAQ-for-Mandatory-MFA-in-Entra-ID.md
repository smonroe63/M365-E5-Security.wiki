There's been a lot of confusion around [this announcement](https://azure.microsoft.com/en-us/blog/announcing-mandatory-multi-factor-authentication-for-azure-sign-in/), so I'll use this FAQ to hopefully assuage some fears based on calls I've had with customers and conversations with the Product Group.

**What is happening?**
> * Multifactor authentication (MFA) will be a requirement for the Azure Portal, the Entra Portal, and the Intune Portal starting in October of 2024. 
> * Multifactor authentication will be required for Azure CLI, Azure PowerShell, Azure mobile app, and Infrastructure as Code (IoC) tools starting in early 2025.

**Will my users be required to use MFA to get into Office or Windows?**
> Users accessing Microsoft 365 services like Outlook, Teams, OneDrive or Enterprise Applications using Single Sign On (SSO) will not be required to use MFA. However, you really, really, REALLY need to protect those identities and get them to register for MFA.

**Is there a Microsoft-managed Conditional Access policy that will magically appear?**
> This requirement will NOT be implemented by a new Microsoft managed Conditional Access policy, but against the portal [Application ID](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication#applications) so excluding Entra ID identities from Conditional Access policies will NOT bypass this requirement

**Will this break things in my environment?**
> It depends. If you have legacy "service accounts" (i.e. a username@domain.com name that could, technically, be used to log into something) running PowerShell, scripts, or some other automation, then those things will stop working. Why? Because they'll be prompted for MFA and never be able to answer the prompt.

**Oh man, stuff is definitely going to break. :( What do I do?**
> Start digging. 
> 1. Find out who isn't using MFA using the [Export-MsIdZaureMfaReport](https://azuread.github.io/MSIdentityTools/commands/Export-MsIdAzureMfaReport/) PowerShell cmdlet. This exports any users that have signed into the Azure Portal, Azure CLI, or Azure PowerShell in the past 30 days.
> 2. Create the [Multifactor Authentication Gaps workbook](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/workbook-mfa-gaps) to get more useful information.
> 3. Create Conditional Access policies in Report-Only mode to see who/what is using these resources and to determine if they would have been blocked from getting in due to no MFA.

**What are my options for the legacy service accounts I find?**
> * Start using [Entra Managed Identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) or [Workload Identities](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-overview) for Service Principals instead of the legacy “service accounts”. Workload identities, such as managed identities and service principals, aren't impacted by MFA enforcement. 
> * Support for external MFA solutions is in preview with [external authentication methods](https://aka.ms/EAMAdminDocs) and can be used to meet the MFA requirement. The legacy Conditional Access custom controls preview won't satisfy the MFA requirement. You should migrate to the external authentication methods preview to use an external solution with Microsoft Entra ID.
> * If you're using a federated Identity Provider (IdP), such as Active Directory Federation Services, Okta, or Ping and your MFA provider is integrated directly with this federated IdP, the federated IdP _must be configured to send an MFA claim_.

**What about Break Glass Accounts? If I exclude them from Conditional Access, they won't be affected, right?**
> **WRONG.** You need to register a security key with these accounts. If you don't, you cannot get into the Azure, Entra, or Intune portal.

**So how do we handle Break Glass Accounts?**
> Use two different Break Glass Accounts with two different FIDO2 type MFA Authentication Methods and different Conditional Access Policies per Break Glass Account. 
> * One could be a FIDO2 USB YubiKey
> * The other can be a Privileged Access Workstation with a Conditional Access Policy restricting access with a different type of FIDO2 key.
>
> For more details, check out: 
> * [Microsoft’s documentation](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access) 
> * [This video by MVP Ru Campbell](https://www.linkedin.com/feed/update/urn:li:activity:7229426595243986944/)
> * [My Writeup](https://github.com/smonroe63/M365-E5-Security/wiki/Entra-ID-Break-Glass-Accounts)

**Will I need to use MFA every time I use a portal?**
> It depends on the session rules you have specified now. If you haven't changed the default lifetime of a token, that is what will be honored. For more details, see this link: [MFA Session Lifetime](https://learn.microsoft.com/en-us/entra/identity/authentication/concepts-azure-multi-factor-authentication-prompts-session-lifetime).

**What if I don't use Azure MFA? Will I have to now?**
> No. As long as your MFA provider is integrated directly with your federated IdP **AND** the federated IdP must be configured to send an MFA claim. Please verify with your federated IdP for detailed instructions.

**We'll never be done in time. :( Can I request an extension?**
> Yes, go to [this link](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication#request-more-time-to-prepare-for-enforcement) for more details. You must be a Global Administrator to make the request.

Source: [Planning for mandatory multifactor authentication for Azure and other administration portals](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication#request-more-time-to-prepare-for-enforcement)

Special thanks to [Jim DeSantis](https://www.linkedin.com/in/jimdes/) for his insight, help, and support on this FAQ.