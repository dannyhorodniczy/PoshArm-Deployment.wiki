New-ArmResourceGroupName creates a new name that could be use for Resource Groups

Default naming convention is
`{projectname}{delimiter}{environmentcode}{delimiter}{context}{delimiter}{location}`
i.e. `projectname-prod-admin-useast`

By default all parts are loaded from the [configuration files](https://github.com/mbernard/PoshArm-Deployment/wiki/Configuration-files). If a part is specified on `New-ArmResourceGroupName` it will override that part.