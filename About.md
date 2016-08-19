Following is what you need to know about the test script:

1. **contact.yaml** is a single file used for assertions on both Cloudfinder and Office365. Currently, test script check all contact defined within a file. You need to define all data contact contains in a format given, otherwise, assertions will fail. All keys must be lower case. 
2. **backup_date** in contact.yaml is not required and if omitted, last backup will be taken for verification.
3. User can enable or disable setting **date** in advanced filter. Default parameter value is true. Date setting turned to be problematic so user is currently not able to specify single date but rather has to specify year, month and day in a following fashion:
`month = '08-'
day = '15'
year = '2016-'`
4. If a user wants to trigger backup manually, there are 3 parameter user needs to specify, namely:
 * **manual_backup** - used to enable or disable manual backup. Set to false by default.
 * **manual_backup_sleep** - used to define wait interval for manual backup to complete. Set to 100 seconds by default.
 * **manual_contact** - since manual backup is done for single contact, if there are multiple contact backup data to be verified, there is no need for system to wait for backup to complete for each single check. Rather, specific contact is tied to manual backup so that waiting is done only for contact data defined for manual backup in contact.yaml.


