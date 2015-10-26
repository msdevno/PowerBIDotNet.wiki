# Multi Tenants

Power BI is on its own a multi-tenant solution, meaning that there is one entry point for all organizations using the solution. This however raises a few challenges for applications wanting to utilize Power BI as its visualization engine, especially for data in transit - typically real time analytics. The main challenge sits in maintenance and how to deal with all this in a good way. Primary objective being that one deployment in a SaaS solution should be capable of pushing to the specific tenants Power BI dashboard. 

## Authentication
The key to being able to do this is how authentication is done for the Power BI APIs. Authentication is the thing that governs which tenant you're working with, and we can use this to our advantage. When using the REST APIs, Power BI needs there to be a authorization bearer token in the request header. This token is something we need to get from Azure Active Directory.

## Azure Active Directory
Every tenant that you want to have a dashboard for needs to be configured with your application getting access to the Power BI Service. This is done through the Azure Portal. Pre requisite of this is that the tenant already has an Azure subscription and an active directory set up and also that Power BI has been set up for the organization. This document does not describe this process.

Start by navigating to the Active Directory feature in the Azure Portal:
![Something](Multi Tenant Images/1.png)

Navigate to the Applications setting tab:
![Something](Multi Tenant Images/2.png)

In the bottom toolbar, Add an application:
![Something](Multi Tenant Images/3.png)

Select that you are adding an application your organization is developing:
![Something](Multi Tenant Images/4.png)

Name the application:
![Something](Multi Tenant Images/5.png)

Set up the URLs - the sign-on URL is the URL that will be redirected to for the OAUTH process when you're authorizing the app. The App ID URI is related to the domain in Active Directory.  Both these URLs can be changed later.  In addition, you can add more than one sign-on (Reply) URL later, which you might want to do with regards to when you're developing it. This URL must be the same being used when authenticating - if this is wrong and you use a URL when authenticating that is not registered, authentication will fail.
![Something](Multi Tenant Images/6.png)

After you've created the application, navigate to the Configure tab:
![Something](Multi Tenant Images/7.png)

Scroll down to the Client ID part - this is important and will be needed for authentication.
![Something](Multi Tenant Images/8.png)

Add a Client Secret key under Keys, for instance set it to 2 years expiration:
![Something](Multi Tenant Images/9.png)

The Client Key gets visible after you save the application:
![Something](Multi Tenant Images/10.png)

As mentioned, you can add a second or more URLs for valid Reply URLs:
![Something](Multi Tenant Images/11.png)

Under permissions to other applications, we want this application to have access to Power BI:
![Something](Multi Tenant Images/12.png)

Find Power BI Service in the list and add it:
![Something](Multi Tenant Images/13.png)

In the delegated permissions dropdown, select all the permissions:
![Something](Multi Tenant Images/14.png)


You now have your tenant set up. Save it and use the Client ID and Client Secret in your application to try to authenticate.






