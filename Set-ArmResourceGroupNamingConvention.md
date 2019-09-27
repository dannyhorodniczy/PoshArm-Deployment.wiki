`Set-ArmResourceGroupNamingConvention` sets the resource group naming convention globally. Every use of [New-ArmResourceGroupName](https://github.com/mbernard/PoshArm-Deployment/wiki/New-ArmResourceGroupName) will now use that naming convention by default.

# Examples
```powershell
Set-ArmResourceGroupNamingConvention "this{delimiter}is{delimiter}project{delimiter}{projectname}"
New-ArmResourceGroupName -ProjectName "posharmdeployement"
# result: this-is-project-posharmdeployement
```