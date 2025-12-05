# Whats is the Inventory Preloader?

The Inventory Preloader is a powerful tool for JAMF administrators that simplifies the management of preload records in JAMF Pro. It allows admins to easily create, update, and review individual preload records or batch-process multiple records at once. Designed to streamline workflows, this tool enhances the accuracy and efficiency of inventory management for devices in JAMF, making onboarding and asset management smoother than ever.

## Prerequisites
* **Access to JAMF Pro:** You need an active JAMF Pro tenant with API access enabled.
* **API Client Setup:** The application requires an API client configured in JAMF Pro with appropriate permissions (see “[Setting up API Role and Client](https://github.com/dobson980/Inventory-Preload-Docs/wiki#setting-up-api-role-and-client-in-jamf)” below).
* **MacOS Version:** JAMF Inventory Preloader is compatible and tested with macOS 15.0 or later.

## Setting up API Role and Client in JAMF

In JAMF go to `Settings` > `System` > `API roles and clients`.  
Click `+ New` under `API Roles` to add a new role.  
Enter a `DisplayName` for your new Role.  
Give the role the following permissions:  
  
`Read Inventory Preload Records`  
`Read Mobile Device Extension Attributes`   
`Read Computer Extension Attributes`  
`Read Departments`  
`Read Buildings`  
`Create Inventory Preload Records`  
`Update Inventory Preload Records`  
`Delete Inventory Preload Records`  

Click `Save`.  
  
<img width="1191" alt="image" src="https://github.com/user-attachments/assets/856f5224-a710-4870-8d49-b9fd8fb20fb6" />  
  

Click `+ New` under `API Clients` to add a new client.  
Enter a `DisplayName` for your new client.  
Select the `role` you created in the previous step.  
Enter an `Access token lifetime`. Default of `60` is sufficient for app functionality.  
`Enable` the API client.  
Click `Save`.  

![image](https://github.com/user-attachments/assets/9cd497c0-fac9-4cf6-9cf6-c0de14708562)  
  
Click `Generate client secret`.  

![image](https://github.com/user-attachments/assets/c3d65e52-9677-4590-b307-082e3e601bc5)

Click `Create Secret`

![image](https://github.com/user-attachments/assets/73d92d39-bed7-42db-8959-3747a238cb5e)

Take note of the `Client ID` and `Client Secret`. You will need these values in [Apply your API settings in the App](https://github.com/dobson980/Inventory-Preload-Docs/wiki#apply-your-api-settings-in-the-app) or [Apply your API settings via Managed App Config](https://github.com/dobson980/Inventory-Preload-Docs/wiki#apply-your-api-settings-via-managed-app-config).

![image](https://github.com/user-attachments/assets/32c425b5-40b1-49b1-b119-b84e09fe356a)

## Platform-specific guides

Inventory Preloader is available on **macOS** and **iOS**. While core functionality is consistent, setup and workflows can differ by platform. Use the appropriate guide below for configuration, UI walkthroughs, and best-practice workflows.

- **[iOS Guide](https://github.com/dobson980/Inventory-Preload-Docs/wiki/iOS)**  
  Mobile-first workflows for on-site and on-the-go edits.

- **[macOS Guide](https://github.com/dobson980/Inventory-Preload-Docs/wiki/MacOS)**  
  Full desktop experience for high-volume review and administration.
