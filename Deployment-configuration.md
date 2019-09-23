# Conventions
## Default configuration path
By default PoshArm-Deployment will look in the current script folder for configuration files.
You can override this behavior by setting the `ConfigurationPath` argument on `Publish-ArmResourceGroup`

## Default configuration file pattern
The default convention for configuration file name is
`ScriptConfiguration.json`
`ScriptConfiguration.[env].json`

# Configuration template
```json
{
  "projectName": "<YOUR PROJECT NAME HERE>",
  "location": "<AZURE LOCATION>",
  "environmentCode": "<PUT YOUR ENV CODE HERE>",
  "context": "infrastructure",
  "version": "1.0",
  "properties": {}
}
```

### ProjectName
Represents the project name or project code name. This value is use in the default convention to generate resource and resource group names

### Location
Location where to deploy the resources
eg. EastUS

### EnvironmentCode
Code of the environment where you are deploying. eg. Dev, QA, Staging, Prod, etc...

# Configuration per environment


# Local configuration per user