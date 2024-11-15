# Whats is the JAMF Inventory Preloader?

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
  
Click `Generate client secret`.  

![image](https://github.com/user-attachments/assets/c3d65e52-9677-4590-b307-082e3e601bc5)

Click `Create Secret`

![image](https://github.com/user-attachments/assets/73d92d39-bed7-42db-8959-3747a238cb5e)

Take note of the `Client ID` and `Client Secret`. You will need these values in [Apply your API settings in the App](https://github.com/dobson980/JAMF-Inventory-Preload-Docs/wiki/JAMF-Inventory-Preloader#apply-your-api-settings-in-the-app) or [Apply your API settings via Managed App Config](https://github.com/dobson980/JAMF-Inventory-Preload-Docs/wiki/JAMF-Inventory-Preloader#apply-your-api-settings-via-managed-app-config).

![image](https://github.com/user-attachments/assets/32c425b5-40b1-49b1-b119-b84e09fe356a)


## Apply your API settings in the App

In the JAMF Inventory Preloader app open Settings (or press ⌘+,). 
 
![image](https://github.com/user-attachments/assets/3f84211e-983a-4909-93db-8cef390148db)

Navigate to the `API` tab of `Settings`.  

**Tenant Field:** Enter your `JAMF tenant URL`, including `https://` at the beginning, but without a trailing `/` at the end.  
**Client Id Field:** Enter the `Client ID` value from your previously created API Client.  
**Secret Field:** Enter the `Secret` value from your previously created API Client.  

![image](https://github.com/user-attachments/assets/5a4c6d29-83f2-4480-91d7-dbf602a75734)

Click `Write to Secure Enclave`.
Look for green check marks to verify that the values were stored securely.  

![image](https://github.com/user-attachments/assets/4ff2dc43-5f9f-47de-a49b-bf63db40bc1d)

Your App is configured and ready for use!

## Apply your API settings via Managed App Config

JAMF Inventory Preload supports Managed App Config! 

You can write your API information to UserDefaults via a policy that runs something similar to:You can write your API information to UserDefaults via a policy that runs something similar to:  

`su -l "$3" -c "defaults write com.dobsonlabs.JAMFInventoryPreloader com.apple.configuration.managed -dict clientid '123456789-client-id-example' tenant 'https://example.jamfcloud.com' secret 'ThisIsAnExampleSecretKey123!'"`  

![image](https://github.com/user-attachments/assets/7039be8e-762a-43be-bc4f-96930ce9a70c)

_**NOTE**_: JAMF Inventory Preloader will clear UserDefaults once the API credentials are ingested and safely stored in Secure Enclave.  

## Using JAMF Inventory Preloader

## Limitations

## Enable Debug Logging

JAMF Inventory Preloader includes verbose logging capabilities to assist with diagnosing issues.

To enable verbose logging, navigate to Settings (`⌘ ,`):  

![image](https://github.com/user-attachments/assets/6bb14edf-31a3-4978-8f85-1a11fe7f8b90)

Switch `Enable Debug Logging` to `On`:  

![image](https://github.com/user-attachments/assets/a35177c7-7330-496f-a04a-4723bb72d8de)

## Viewing debug logs

After enabling debug logging in Settings, you can view the logs in the terminal by running:
`log stream --predicate 'subsystem == "com.dobsonlabs.JAMFInventoryPreloader" AND category == "IPdebug"' --debug`  

![image](https://github.com/user-attachments/assets/437504af-102e-47f0-90bb-6edee0d06927)

To view logs in the Console app, first enable `Include Info Messages` and `Include Debug Messages` from the Action menu:

![image](https://github.com/user-attachments/assets/c49c54a8-17cc-489e-8d40-0a7f533c92c0)

Begin streaming logs and filter by `category:IPdebug` or `subsystem:com.dobsonlabs.JAMFInventoryPreloader`

![image](https://github.com/user-attachments/assets/c859d075-2073-4729-ad79-3e98d5f15d97)  

## Troubleshooting

If your keychain becomes corrupted you can manually clear it via the command line. 

Start by closing JAMF Inventory Preloader. Run the application with --clear-keychain command:

`open -a "/Applications/JAMF Inventory Preloader.app" --args --clear-keychain`

The application will open briefly and then close. Restart the application, and the keychain will be reset, ready for a fresh setup.
