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

### PowerShell Module: Tutorial

[PowerShell Module: Tutorial](https://nmehelp.getnerdio.com/hc/en-us/articles/26124355338893-PowerShell-Module-Tutorial)
