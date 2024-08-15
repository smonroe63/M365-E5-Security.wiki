## Why a Break Glass Account? ##
Break glass accounts get their name from the "olden days" of fire extinguishers or other emergency equipment kept behind glass that could be broken in case of, you know, an emergency:

![image](https://github.com/user-attachments/assets/45b482d1-6f63-4e88-9e7f-8170a5d082c3)

Point is, you may have an issue that requires you to get back into Entra ID. Hence, the break glass account (BGA).

## Best Practices ##
* **Type of Account**: Your BGA should be cloud-only (i.e. not synced from another IDP) and should have the Global Administrator role. 
* **Total accounts**: No more than two (enter your own Sith joke here).
* **Type of Authentication**: The old thinking around this was to have a very long password (think 32 characters) written and stored in an off-site location. Now, though, I would recommend using something more secure, like a FIDO2 hardware token. I still recommend storing this key off-site in a locked-up drawer or safe.
* **Conditional Access**: Ensure that every Conditional Access (CA) policy excludes the BGA. This might require automating the creation of CA policies using something like [Microsoft365DSC](https://microsoft365dsc.com/user-guide/get-started/introduction/).
* **Alerting**: Ensure alerting is set up anytime this account is signed into. You need maximum visibility on this account!

## Scenarios ##
* CA policies are extremely powerful and it's possible to lock every user out your tenant with just one. As mentioned above, make sure you exclude your BGA from _every_ CA policy you make. 

![image](https://github.com/user-attachments/assets/a59c31a5-131a-4d8e-9eb9-5327903b1a85)

* Additionally, in the event you aren't using [Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) (PIM) for your highly privileged roles, an attacker could get access to an administrative account and start doing some damage. If you're quick and you're lucky, you may be able to use the BGA to disable the account doing damage in your tenant. That said? Use PIM!

![image](https://github.com/user-attachments/assets/84046840-327c-4f72-97ec-f082218c7234)

## Practice Makes Perfect ##
If you have disaster recovery plan (and you better!), include the BGA in the plan. Ensure you practice how to get to the account and the credentials, who has access to the credentials, how long it takes to get them, etc.  

## Conclusion ## 
Make sure you have a break glass account to ensure you don't get locked out of your tenant and can make changes in the event of a disaster. Thanks for reading!