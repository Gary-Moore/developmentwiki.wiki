## Resource groups

#### Create resource group
```
az group create -n <name> -l <location>
```

## Azure Active Directory

### Service principals

#### Create service principal and configure its access to Azure resources (RBAC)
```
az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/{subscription id}" --name="{sp name}"
```
#### Get SP information
```
az ad sp show --id {appId} --query "{objectId:@.objectId}"
```
