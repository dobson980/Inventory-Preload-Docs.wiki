## Apply your API settings in the App

In the Inventory Preloader app open Settings.

<p>
<img src="https://github.com/user-attachments/assets/d5c8e8d3-cc48-4928-a623-6a85d05c2464" alt="Settings screen" width="350" />
<p>

Apply your API credentials in the app. If you have not completed setup yet, see **[Setting up API Role and Client in Jamf](https://github.com/dobson980/Inventory-Preload-Docs/wiki#setting-up-api-role-and-client-in-jamf)**.

<p>
<img src="https://github.com/user-attachments/assets/796f22d5-4b6c-4e18-95f0-59bd7089b246" alt="Enter API Credentials" width="350" />
<p>

Select 'Save' to write the credentials to Secure Enclave.
Look for green check marks to verify that the values were stored securely.

<p>
<img width="350" alt="Green Checkmarks" src="https://github.com/user-attachments/assets/7fe0ee7a-2ede-4fbe-bb0e-a161834a815d" />
<p>

Your App is configured and ready for use!

## Apply your API settings via Managed App Config
Inventory Preloader is designed to utilize managed app config. You can use JAMF to write your API credentials when deploying Inventory Preloader.

## Using Inventory Preloader

### Search for a Device

On the Home Screen, enter a serial number into the search bar and tap 'Search' to start a lookup.

<p>
<img width="350" alt="Search for Record" src="https://github.com/user-attachments/assets/ff8c7cce-37f3-4e23-ba41-b4de8b99259a" />
<p>

### Create a new record

If the record you searched does not exist, you will be prompted to create it.

<p>
<img width="350" alt="Record Not Found" src="https://github.com/user-attachments/assets/2aa44b1c-9275-455b-af3e-58e6f788293a" />
<p>

Complete the record fields as desired and click the ‘Create Record’ button to proceed.

<p>
<img width="350" alt="Populate a new record" src="https://github.com/user-attachments/assets/b55bb7f9-0f6a-4237-bb96-9e867f61c3f5" />
<p>

You will receive confirmation once the record has been successfully written to your JAMF tenant.

<p>
<img width="350" alt="Record Created" src="https://github.com/user-attachments/assets/719fa810-b392-4430-8a46-76626acdf8ff" />
<p>

### Delete a record

Load a record into context, and expand the 'Action Menu'.

<p>
<img width="350" alt="Action Menu" src="https://github.com/user-attachments/assets/d7e285d3-4280-40de-be5c-04eb1f94bd45" />
<p>

Tap 'Delete'

<p>
<img width="350" alt="Delete Action Menu Item" src="https://github.com/user-attachments/assets/07a2747b-06a2-4977-9041-89fafe1161ec" />
<p>

Confirm whether you want to proceed with deleting the record.

<p>
<img width="350" alt="Deletion Confirmation" src="https://github.com/user-attachments/assets/72ec89e2-2ecb-4629-8229-4c652480cffb" />
<p>

You will receive confirmation if the record is successfully deleted.

<p>
<img width="350" alt="Record Deleted" src="https://github.com/user-attachments/assets/dc0eedaf-bed0-4d20-b19d-f0b786e1bab3" />
<p>

### Editing A Record

Search for an existing record, make the necessary edits, and click the ‘Save Record’ button.

<p>
<img width="350" alt="Save Record" src="https://github.com/user-attachments/assets/28ab643a-fd06-4b1c-aa41-c32cf8a58e11" />
<p>

A confirmation message will indicate if the edit was successful.

<p>
<img width="350" alt="Save Confirmation" src="https://github.com/user-attachments/assets/e1bbe1f7-fbb3-470b-89b3-108543da5300" />
<p>

### Field Visibility

Load a record into context. Tap the 'Field Visibility' button.

<p>
<img width="350" alt="Field Visibility Button" src="https://github.com/user-attachments/assets/d8d122c9-7407-49d2-b45f-61e6b741cb16" />
<p>

Check or uncheck fields to show or hide specific fields in the Preload record form.

<p>
<img width="350" alt="Select Fields" src="https://github.com/user-attachments/assets/82f2d3f8-8ece-4af7-8db9-d88d1f775875" />
<p>

**Important:** If a field is hidden but contains data when saving or creating a record, the data in the hidden field will not be written to JAMF. A warning will appear to alert you of potential data loss.

<p>
<img width="350" alt="image" src="https://github.com/user-attachments/assets/8d0b77a9-2903-465a-9744-474e98d970cc" />
<p>

### Using the Inventory List

### Refreshing the Inventory List

