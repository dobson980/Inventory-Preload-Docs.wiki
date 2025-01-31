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

## Launching Inventory Preloader for the first time

When you launch the application for the first time, you'll be prompted to grant access to three keychain values. The Inventory Preloader relies on these keychain values to access API credentials stored in the secure enclave. Make sure to select `Always Allow` for each prompt to ensure seamless functionality.  

![image](https://github.com/user-attachments/assets/23c5849b-b3e7-4283-8f67-38aea19a6b4e)
![image](https://github.com/user-attachments/assets/0a8d2777-c253-430c-8d4b-a7bc8feedb94)
![image](https://github.com/user-attachments/assets/44a8116b-9780-4134-881f-1a6d5a43d9f1)

## Apply your API settings in the App

In the Inventory Preloader app open Settings (or press ⌘+,). 
 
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

Inventory Preloader is designed to utilize managed app configure, which translates to user defaults on macOS. You can use a JAMF script to write your API credentials to user defaults for distributing Inventory Preloader. We acknowledge that this is not the ideal method for storing credentials; therefore, the Inventory Preloader application will clear UserDefaults once the API credentials have been ingested and securely stored in the Secure Enclave.

You can write your API information to UserDefaults via a policy that runs something similar to:You can write your API information to UserDefaults via a policy that runs something similar to:  

`su -l "$3" -c "defaults write com.dobsonlabs.InventoryPreloader com.apple.configuration.managed -dict clientid '123456789-client-id-example' tenant 'https://example.jamfcloud.com' secret 'ThisIsAnExampleSecretKey123!'"`  

![image](https://github.com/user-attachments/assets/7039be8e-762a-43be-bc4f-96930ce9a70c)

_**NOTE**_: Inventory Preloader will clear UserDefaults once the API credentials are ingested and safely stored in Secure Enclave.  

## Using Inventory Preloader

### Search for a Device

In the Preload tab, enter a serial number into the search bar and press Enter to start the search.

![image](https://github.com/user-attachments/assets/ffe1b13d-591d-4d4b-9227-d6cd7ac18de4)

### Create a new record

If the record you searched does not exist, you will be prompted to create it.

![image](https://github.com/user-attachments/assets/0044fae6-8393-4173-9b12-7cc7568b46f9)

Complete the record fields as desired and click the ‘Create a New Record’ button to proceed.

![image](https://github.com/user-attachments/assets/431a3e1e-3b2d-4e9a-af9f-a108e67838db)

You will receive confirmation once the record has been successfully written to your JAMF tenant.

![image](https://github.com/user-attachments/assets/a75ab4f1-1c8d-4699-aace-96cc4bb73222)

### Delete a record

Search for the record and click the delete button.

![image](https://github.com/user-attachments/assets/fcb0e117-7b37-492c-aa54-9bf6fd1efc17)

Confirm whether you want to proceed with deleting the record.

![image](https://github.com/user-attachments/assets/cdaa5ff5-3bcb-48c1-828a-68c7704c4088)

You will receive confirmation if the record is successfully deleted.

![image](https://github.com/user-attachments/assets/6d33a4e9-928b-4a7b-a09b-cbedde1ccd69)

### Editing A Record

Search for an existing record, make the necessary edits, and click the ‘Save Current Record’ button.

![image](https://github.com/user-attachments/assets/32fa2770-dfb6-4906-9d6a-2210585c1e3a)

A confirmation message will indicate if the edit was successful.

![image](https://github.com/user-attachments/assets/b72346cb-555d-4961-b392-e4abf8135aec)

### Field Visibility

Use the ‘Toggle Field Visibility’ button to show or hide specific fields in the Preload record form.

![image](https://github.com/user-attachments/assets/f3a2cea8-53d7-46f5-834c-eb03da53dd29)

**Important:** If a field is hidden but contains data when saving or creating a record, the data in the hidden field will not be written to JAMF. A warning will appear to alert you of potential data loss.

![image](https://github.com/user-attachments/assets/305e16df-1231-41ac-a270-5f1385f3a47d)

### Using Inventory View

When the app launches, all preload inventory records are retrieved and displayed in the Inventory table.

![image](https://github.com/user-attachments/assets/e86754dd-5225-4a43-9a16-d54c5e00a71a)

The total count of all inventory preload records is displayed in the bottom bar.

![image](https://github.com/user-attachments/assets/8346d87a-3640-461f-814e-8d36a678df8d)

To manage the potentially large number of preload records, data is not automatically refreshed after editing, creating, or deleting individual records. The “Last Refreshed” section in the bottom bar indicates the most recent update to the table.

![image](https://github.com/user-attachments/assets/137093c4-617a-4dbf-8590-4aed44225917)

### Refreshing the Inventory Table

You can refresh the Inventory Table using the ‘Refresh Data’ button. The process may take a few minutes, depending on the number of preload records in your tenant.

![image](https://github.com/user-attachments/assets/41009ae1-bbc6-4911-95ba-4ad21738380b)

The search bar allows you to filter devices based on the fields available in the Inventory Table.

![image](https://github.com/user-attachments/assets/3f5b9b92-7a62-4891-9a42-fd83b512bca0)

The right-click context menu for any row allows you to initiate Delete or Edit workflows for the selected inventory record.

![image](https://github.com/user-attachments/assets/87dec61c-3a5d-448d-894c-12c4760100eb)

## Enable Debug Logging

JAMF Inventory Preloader includes verbose logging capabilities to assist with diagnosing issues.

To enable verbose logging, navigate to Settings (`⌘ ,`):  

![image](https://github.com/user-attachments/assets/6bb14edf-31a3-4978-8f85-1a11fe7f8b90)

Switch `Enable Debug Logging` to `On`:  

![image](https://github.com/user-attachments/assets/a35177c7-7330-496f-a04a-4723bb72d8de)

## Viewing debug logs

After enabling debug logging in Settings, you can view the logs in the terminal by running:
`log stream --predicate 'subsystem == "com.dobsonlabs.InventoryPreloader" AND category == "IPdebug"' --debug`  

![image](https://github.com/user-attachments/assets/437504af-102e-47f0-90bb-6edee0d06927)

To view logs in the Console app, first enable `Include Info Messages` and `Include Debug Messages` from the Action menu:

![image](https://github.com/user-attachments/assets/c49c54a8-17cc-489e-8d40-0a7f533c92c0)

Begin streaming logs and filter by `category:IPdebug` or `subsystem:com.dobsonlabs.InventoryPreloader`

![image](https://github.com/user-attachments/assets/c859d075-2073-4729-ad79-3e98d5f15d97)  

## Troubleshooting

If the keychain becomes corrupted, you can manually reset it via the command line.

First, close the Inventory Preloader application. Then, run the application with the --clear-keychain command:

`open -a "/Applications/Inventory Preloader.app" --args --clear-keychain`

The application will open briefly and then close. Restart the application, and the keychain will be reset, ready for a fresh setup.
