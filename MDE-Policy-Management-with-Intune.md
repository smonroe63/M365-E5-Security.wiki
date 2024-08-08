## Too Many Choices? ##
Admittedly, managing Microsoft Defender for Endpoint (MDE) policies can be somewhat confusing. You can manage them with Local Policy, GPO, PowerShell, SCCM, Intune/other MDMs and, finally, from the Security portal itself. Today, I want to focus on the meanings of the policies in Intune in the Endpoint Security node and how they apply to different devices.

## Endpoint Security Node ##

If you go to Intune and select the Endpoint Security node, you will find all of your options to manage security settings on devices in your environment:

![image](https://github.com/user-attachments/assets/1194d8ef-6928-4ad9-b355-ca56477c283a)

From here, you can manage your AV, BitLocker, Attack Surface Reduction rules, etc. If you select these nodes, you may see some settings that seem redundant:

![image](https://github.com/user-attachments/assets/50dffaff-ba32-4d32-a0e2-c72a851eb30e)

## Settings Defined ##

**Windows 10 and later (ConfigMgr)**: This refers to any _Cloud Attached_ SCCM clients. Not to be confused with co-managed clients.

**Windows 10 and later**: This refers to _Intune enrolled and managed_ devices. This means any Windows device that is enrolled in Intune and receives policies from Intune. It could also include co-managed devices!

**Windows 10, Windows 11, and Windows Server**: This refers to any devices managed by _MDE_. These policies will typically apply to Intune enrolled _and_ Microsoft Defender for Endpoint managed devices. 

Confused? Read on!

## Intune Enrolled vs. Microsoft Defender for Endpoint Managed ##

Intune doesn't manage servers and it's unlikely it ever will. However, devices that have been onboarded into MDE will show up in Intune with limited information and shown as managed by MDE:

![image](https://github.com/user-attachments/assets/12739549-4344-42e3-85ce-2b129cbe6f0c)

For those devices, select **Windows 10, Windows 11, and Windows Server** for your policy. Additionally, those policies are a mirror of policies created in the Security Center.

**Intune:**
![image](https://github.com/user-attachments/assets/31c120a8-e20c-4988-9d78-898d1d7dc75c)

**Security Center, under Endpoints > Configuration Management > Endpoint security policies:**
![image](https://github.com/user-attachments/assets/6b573aae-35cd-46b6-9efe-454d5247b7f4)

Note the target in both cases clarifies **mdm** (in this case, Intune) and **microsoftSense** (i.e. Microsoft Defender for Endpoint), meaning this policy will work for both types of devices.

## Conclusion ##
While the abundance of ways to manage MDE may appear to be confusing at first, the goal is to provide flexibility to organizations in how they choose to manage. Some organizations may not want the Security team accessing Intune and vice versa. Some organizations' security teams may work hand in hand with the device management teams and Intune access isn't an issue. Regardless, there are many ways to manage these security settings, and you'll need to choose the best one(s) for you and your org. 

