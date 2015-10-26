# Multi Tenants

Power BI is on its own a multi-tenant solution, meaning that there is one entry point for all organizations using the solution. This however raises a few challenges for applications wanting to utilize Power BI as its visualization engine, especially for data in transit - typically real time analytics. The main challenge sits in maintenance and how to deal with all this in a good way. Primary objective being that one deployment in a SaaS solution should be capable of pushing to the specific tenants Power BI dashboard. 

## Authentication
The key to being able to do this is how authentication is done for the Power BI APIs. Authentication is the thing that governs which tenant you're working with, and we can use this to our advantage. When using the REST APIs, Power BI needs there to be a authorization bearer token in the request header. This token is something we need to get from Azure Active Directory.

Below shows an image of what we want to accomplish:
![](Multi Tenant Images/1.png)

### Topology
The topology of a multi tenant solution would be something like below:
![](Multi Tenant Images/2.png)

## Tenancy Storage
In the library you'll find [ConfigurationForTenants](https://github.com/msdevno/PowerBIDotNet/blob/master/Source/PowerBIDotNet/ConfigurationForTenants.cs). This is an implementation for saving relevant configuration data for a tenant into Azure Table Storage. All you need to do is provide it with a [StorageConfiguration](https://github.com/msdevno/PowerBIDotNet/blob/master/Source/PowerBIDotNet/StorageConfiguration.cs) object with relevant AccountName and AccessKey for your storage account. 

	var storageConfiguration = new StorageConfiguration {
		AccountName = "[Your Storage AccountName]",
		AccessKey = "[Your Storage AccessKey]"
	}

Once you have this you can use it for getting configuration for a tenant : 

	var configurationForTenants = new ConfigurationForTenants(storageConfiguration);
	var configuration = configurationForTenants.GetFor("Tenant Name");

The [TenantConfiguration](https://github.com/msdevno/PowerBIDotNet/blob/master/Source/PowerBIDotNet/TenantConfiguration.cs) object contains amongst other things the different tokens. So after authentication you would stick the tokens into this and save it:

	configuration.AccessToken = "{The access token returned from authentication}";
	configuration.RefreshToken = "{The refresh token returned from authentication}";

	configurationForTenants.Save(configuration);


If you want to get all the tenants and their configuration, you simply call the GetAll() method:

	var tenantsConfiguration = configurationForTenants.GetAll();

