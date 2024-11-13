# Welcome to the JAMF Inventory Preload wiki!

## Whats is the JAMF Inventory Preloader?

The JAMF Inventory Preloader is a powerful tool for JAMF administrators that simplifies the management of preload records in JAMF Pro. It allows admins to easily create, update, and review individual preload records or batch-process multiple records at once. Designed to streamline workflows, this tool enhances the accuracy and efficiency of inventory management for devices in JAMF, making onboarding and asset management smoother than ever.

## Prerequisites
* **Access to JAMF Pro:** You need an active JAMF Pro tenant with API access enabled.
* **API Client Setup:** The application requires an API client configured in JAMF Pro with appropriate permissions (see “Setting up API Role and Client” below).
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
`Create Inventory Preload Records`  
`Update Inventory Preload Records`  
`Delete Inventory Preload Records`  

Click `Save`.  
  
![image](https://github.com/user-attachments/assets/3ad133de-b898-4df3-a473-6cb87a109d9f)
  
Click `+ New` under `API Clients` to add a new client.  
Enter a `DisplayName` for your new client.  
Select the `role` you created in the previous step.  
Enter an `Access token lifetime`. Default of `60` is sufficient for app functionality.  
`Enable` the API client.  
Click `Save`.  

![image](https://github.com/user-attachments/assets/9cd497c0-fac9-4cf6-9cf6-c0de14708562)  
  
Take note of the `Client ID`, you will need it in a future step.  
Click `Generate client secret`.  

![image](https://github.com/user-attachments/assets/c3d65e52-9677-4590-b307-082e3e601bc5)

Click `Create Secret`

![image](https://github.com/user-attachments/assets/73d92d39-bed7-42db-8959-3747a238cb5e)


## Apply your API settings in the App

In the JAMF Inventory Preloader app open Settings (or press ⌘+,).  
![image](https://github.com/user-attachments/assets/3f84211e-983a-4909-93db-8cef390148db)

Navigate to the **API** tab of **Settings**. 

## Apply your API settings via Managed App Config

## Using JAMF Inventory Preloader

## Limitations

## Logs and Troubleshooting
