## Trainers:

* Mariano Colon, (Partner SE) - [mcolon@getnerdio.com](mailto:mcolon@getnerdio.com)
* Greg Roberson (Principal SE) - [groberson@getnerdio.com](mailto:groberson@getnerdio.com)
* Chad Fisque (Partner Development Manager) - cfrisque@getnerdio.com

## Atendee List:

* Bob Allred – [bob.allred@rightsys.com](mailto:bob.allred@rightsys.com)
* David Reinke - [david.reinke@rightsys.com](mailto:david.reinke@rightsys.com)
* Sam Cespedes - [sam.cespedes@rightsys.com](mailto:sam.cespedes@rightsys.com)
* Kendall Huseman - [kendall.huseman@rightsys.com](mailto:kendall.huseman@rightsys.com)
* Paul Bean – [paul.bean@rightsys.com](mailto:paul.bean@rightsys.com)

---

## Day 1

### 1 - Pre-Sales Selling and Positioning Nerdio Overview - Sales Led Training delivered by the Nerdio team as the kickoff.

    * Nerdio Sales and Positioning and Market Overview
    * Nerdio Technical Solutions Overview

*Nerdio University  Content*

[Nerdio Manager for Enterprise Foundations (NME-201) ](https://university.getnerdio.com/learn/learning-plans/3/nerdio-manager-for-enterprise-foundations-nme-201)

### Sample Nerdio Discovery Questions

Brownfield

    Review if user has the proper perms (subs owner & global admin).
    Validate if AD or Entra ID deployment.
    Validate the network configuration (VNET sizing and NAT).
    Validate the location of users and applications.
    Make sure the client has the app installed and manuals.
    Validate if the client has the right Microsoft licensing for what they are trying to achieve (Intune, EntraID P1/P2, Defender, O365).
    Validate the client has enough VM quotas in the selected region.
    Enable resource provider.
    Ask about he application list for all the use cases.
    Ask about the security software that has to be installed on the AVDs.
    Ask if there are any regulations the client needs to follow.
    Validate if any user information has to be migrated from the existing solution into Azure (Profiles and other documents).

Greenfield

    Validate if the client plans to use AD or EntraID as the identity provider.
    Validate if the client has an existing Azure Tenant they want to use, or a new one has to be created.
    Validate on which regions the users and the application servers are located, to choose the best Azure region for the deployment.
    Ask about he application list for all the use cases.
    Ask about the security software that has to be installed on the AVDs.
    Ask if there are any regulations the client needs to follow.


20 Minute Break

    Azure Cloud Review Topics based on the ESLZ Architecture

### 2 - Azure Fundamentals Topics

    ESLZ
    Tenant
    Subscriptions
    Resource Groups
    Tags
    VNET's
    Workloads

### 3 - AVD Fundamentals Topics

    Published Apps
    Desktops
    Storage
    Profiles
    EntraID's
    Intune Enrollment

---

## Day 2

### 4 - Nerdio NME Specific Training

    * Nerdio Portal Overview and Demo (NME)
          * Full Portal Walk Through

    * Nerdio Lab for AVD Overview

([Nerdio for Azure Virtual Desktop Deployment Made Easy!](https://r.search.yahoo.com/_ylt=AwrFPliDRrBoguInAhOXnIlQ;_ylu=c2VjA2NkLWF0dHIEc2xrA3NvdXJjZQR2dGlkA1E0MjAyNS1TRARydXJsA2h0dHBzOi8vd3d3LnlvdXR1YmUuY29tL3dhdGNoP3Y9UHd4WWlZakNXNnM-/RV=2/RE=1756411651/RO=10/RU=https%3a%2f%2fwww.youtube.com%2fwatch%3fv%3dPwxYiYjCW6s/RK=2/RS=Lp5F5xwuk9aCVESMPr55FCu6S7U-))

20 Minute Break

### 5 - Azure Labs for Post Sales - Self Paced - (Latitude Instructor)

   Nerdio NME Lab - Build an Nerdio POC in Azure Lab Subscription

    Note: *GLOBAL ADMIN PERMISSIONS ARE REQUIRED* for the EntraID USer Scope Provisioning. 

[Azure free account](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account)

[Use the Remote Desktop client to connect to Azure Virtual Desktop](https://learn.microsoft.com/en-us/previous-versions/remote-desktop-client/connect-windows-cloud-services?tabs=windows-msrdc-msi)

## Training Wrap-Up and Next Steps

---

## Nerdio and Azure Resources

### Deploy Nerdio from an Azure Workbook

### Deploy Nerdio Applications into an Enviornment

<# Run Each Line Separately in CloudShell. This is very useful if you just want 
to change the App Name or when you have multiple Nerdio Installs in the same Tenant.

    $Script = PASTE CLOUDSHELL SCRIPT HERE, REMOVE INITIAL AMPERSAND

    #>

    $NewApp = "NewAppNameHere"

    # $Script = PASTE CLOUDSHELL SCRIPT HERE, REMOVE INITIAL AMPERSAND

    $Script = ([ScriptBlock]::Create(($Script -replace "nerdio-nmw-app","$NewApp")))

    & $Script

### Deploy Nerdio Manager from a Custom Template

[Nerdio Manager from a Custom JSON Template](https://nmmhelp.getnerdio.com/hc/en-us/articles/26125586108557-Deploy-Nerdio-Manager-from-a-Custom-Template)

[Nerdio NME nmm-live-maintenance URL](https://nmm-live-maintenance.azurewebsites.net/DeploymentTemplates/nmm_2.5.1.json)

### Deploy Nerdio NME From ARM Template

[ARM Template](https://github.com/ScottMetzel/NME-Azure?tab=readme-ov-file)

### Nerdio Manager for Enterprise - Hybrid Azure Virtual Desktop with Azure Local

[Nerdio Manager for Enterprise](https://nerdiocon.com/wp-content/uploads/2025/04/BRS56_AVD-and-Azure-Local-NerdioCon25-FINAL.pdf)

### NME-CE is available through the Azure marketplace. 

Just like the paid version. In fact, you select and install the regular version of Nerdio Manager to start with. Once installed you have three options. By clicking on the highlighted banner at the top of Nerdio Manager, you can choose to:

    Keep using it in trial mode: For proof-of-concept and production purposes.

    Upgrade to a paid version: For production workloads.

    Move to Community Edition: For private lab purposes only. Send the support team an email ([nme.support@getnerdio.com](mailto:nme.support@getnerdio.com)) with your Install ID and we will assign the Community Edition license.)
