## Launching Inventory Preloader for the first time

When you launch the application for the first time, you'll be prompted to grant access to three keychain values. The Inventory Preloader relies on these keychain values to access API credentials stored in the secure enclave. Make sure to select `Always Allow` for each prompt to ensure seamless functionality.  

<img width="350" alt="tenant" src="https://github.com/user-attachments/assets/2a85a045-efe9-40c5-83b3-7bb113c4aae5" /><br>
<img width="350" alt="client" src="https://github.com/user-attachments/assets/b54214b9-4c79-4631-8397-78d85fed3af9" /><br>
<img width="350" alt="secret" src="https://github.com/user-attachments/assets/120d2db3-ec4f-4ebb-8635-7996a1bec5ec" />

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

You can write your API information to UserDefaults via a policy that runs something similar to:  

`su -l "$3" -c "defaults write com.dobsonlabs.InventoryPreloader com.apple.configuration.managed -dict clientid '123456789-client-id-example' tenant 'https://example.jamfcloud.com' secret 'ThisIsAnExampleSecretKey123!'"`  

![image](https://github.com/user-attachments/assets/7039be8e-762a-43be-bc4f-96930ce9a70c)

## Using Inventory Preloader

### Search for a Device

In the Preload tab, enter a serial number into the search bar and press Enter to start the search.

<img width= "900" alt="search for record" src="https://github.com/user-attachments/assets/8e82329c-15fe-464e-aa61-7bbe05f602f0" />

### Create a new record

If the record you searched does not exist, you will be prompted to create it.

<img width="350" alt="create record" src="https://github.com/user-attachments/assets/f4388e6d-1020-4376-b04a-bd62631609a7" />

Complete the record fields as desired and click the ‘Create a New Record’ button to proceed.

<img width="900" alt="create record" src="https://github.com/user-attachments/assets/f87083d8-47c7-447f-8b5b-2f793ee48c05" />

You will receive confirmation once the record has been successfully written to your JAMF tenant.

<img width="350" alt="create record confirmation" src="https://github.com/user-attachments/assets/116d7e82-b915-42ad-945c-e8fba656cc1c" />

### Delete a record

Search for the record and click the delete button.

<img width="1000" alt="delete record" src="https://github.com/user-attachments/assets/1957c2b5-5471-4ccf-a88a-ff2b0c58b141" />

Confirm whether you want to proceed with deleting the record.

<img width="350" alt="deletion confirmation" src="https://github.com/user-attachments/assets/7648923f-b483-4507-9e4f-c50ffbb8c93c" />

You will receive confirmation if the record is successfully deleted.

<img width="350" alt="deletion success" src="https://github.com/user-attachments/assets/22d9e86e-b8f4-4381-9ae1-2b6b1ecffbc3" />

### Editing A Record

Search for an existing record, make the necessary edits, and click the ‘Save Current Record’ button.

<img width="900" alt="edit image" src="https://github.com/user-attachments/assets/270ea1a9-0c3d-4305-885f-b49986fa0856" />

A confirmation message will indicate if the edit was successful.

<img width="350" alt="edit confirmation" src="https://github.com/user-attachments/assets/28d4b578-8f38-49f1-a461-0e2459348abc" />

### Field Visibility

Use the ‘Toggle Field Visibility’ button to show or hide specific fields in the Preload record form.

<img width="900" alt="preload field toggles" src="https://github.com/user-attachments/assets/7933f24b-9044-461b-a9ae-026bc74df748" />

**Important:** If a field is hidden but contains data when saving or creating a record, the data in the hidden field will not be written to JAMF. A warning will appear to alert you of potential data loss.

<img width="900" alt="field toggle warning" src="https://github.com/user-attachments/assets/fcfccb2b-89bf-4d19-bb55-73073a441464" />

### Using Inventory View

When the app launches, all preload inventory records are retrieved and displayed in the Inventory table.

As you update records and push changes to Jamf, the app also updates your local cache so your edits are reflected immediately in the Inventory View. If you are working in a shared environment where other administrators may be updating preload records, you should periodically refresh to ensure you are viewing the latest data.

<img width="900" alt="Inventory Record List" src="https://github.com/user-attachments/assets/d53b83c3-1853-46f4-9f54-7bbe1c1f0fd6" />

The total count of all inventory preload records is displayed in the bottom bar.

<img width="150" alt="record count" src="https://github.com/user-attachments/assets/5567752a-36f3-4989-a0cd-6fbe50200d15" />

To manage the potentially large number of preload records, data is not automatically refreshed after editing, creating, or deleting individual records. The “Last Refreshed” section in the bottom bar indicates the most recent update to the table.

<img width="150" alt="last refresh" src="https://github.com/user-attachments/assets/82e7d60a-2a5c-4353-96e8-7e2e91e97965" />

#### Refreshing the Inventory Table

You can refresh the Inventory Table using the ‘Refresh Data’ button. The process may take a few minutes, depending on the number of preload records in your tenant.

<img width="900" alt="record refresh" src="https://github.com/user-attachments/assets/29ed2c74-7f85-41ee-81d0-d56dbc00fb32" />

#### Inventory View Search

Use the search bar to locate records using any preload field. The search engine evaluates all available preload fields for each record. This makes it an efficient way to find specific devices or validate preload data without opening individual records.

<img width="900" alt="search records" src="https://github.com/user-attachments/assets/bb5fea12-a48c-406c-8a10-2db62eb723bd" />

The right-click context menu for any row allows you to initiate Delete or Edit workflows for the selected inventory record.

<img width="900" alt="right click context menu" src="https://github.com/user-attachments/assets/db02e55a-2f76-440a-a658-2d588edf210f" />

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
