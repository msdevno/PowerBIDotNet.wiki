# Multi Tenants

Power BI is on its own a multi-tenant solution, meaning that there is one entry point for all organizations using the solution. This however raises a few challenges for applications wanting to utilize Power BI as its visualization engine, especially for data in transit - typically real time analytics. The main challenge sits in maintenance and how to deal with all this in a good way. Primary objective being that one deployment in a SaaS solution should be capable of pushing to the specific tenants Power BI dashboard. 

## Authentication
The key to being able to do this is how authentication is done for the Power BI APIs. Authentication is the thing that governs which tenant you're working with, and we can use this to our advantage. When using the REST APIs, Power BI needs there to be a authorization bearer token in the request header. This token is something we need to get from Azure Active Directory.

### Topology
The topology of a multi tenant solution would be something like below:
![](Multi Tenant Figure.png)

